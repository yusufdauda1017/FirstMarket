# FirstMarket (FirstMaket)

A marketplace application for browsing products, placing orders and coordinating checkout, payments and fulfilment. Customers can pay in full using direct payment processing or use product-specific instalment plans where available.

**Status:** Active development · [Source](https://github.com/yusufdauda1017/FirstMarket/tree/develop) · [Project website](https://firstmaket.com/) (hosting returned HTTP 403 — app stopped — on 1 January 2027)

**Flutter mobile application:** ongoing development; source code is not included in this repository at present.

## Why this project exists

The application models the interactions between customers, vendors, administrators, support and logistics teams in a multi-vendor commerce system. Its core engineering problem is maintaining accurate order and payment state across an asynchronous checkout and fulfilment workflow.

## Key workflows in the source

| Area | Implementation evidence |
|---|---|
| Storefront | Product cards and catalogue, search and filtering interfaces, product detail pages |
| Customer experience | Cart, checkout, address and price breakdown, promotions and order views |
| Payments | Paystack payment initialization and verified webhook handling; pending checkout sessions |
| Product-specific instalments | Savings goal service and plan payment records; frozen product prices and progress tracking |
| Vendor operations | Product listing, approval and moderation, vendor portal and fulfilment |
| Operations | Administrator, finance, support and logistics dashboards with permissions and audit-related code |
| Authentication | Registration, login, verification, session handling and two-factor-related workflows |

The current source uses a direct checkout-payment-confirmation workflow, rather than a general customer wallet. Product-plan instalments are a distinct workflow; they are not proof of lending, banking or a production financial service. Conditional pay-on-delivery paths are represented in source and tests but should be enabled only after configuration and operational review.

## Technology stack

| Layer | Stack |
|---|---|
| Frontend | React 18, TypeScript 5, Inertia.js 2, Tailwind CSS 3, Vite 6 |
| Backend | PHP 8.2+, Laravel 12, Sanctum, Socialite, Spatie Permission |
| Data | Laravel migrations and Eloquent; local MariaDB and MySQL configuration |
| Payments | Paystack |
| Quality | Pest, Laravel Pint, Larastan/PHPStan, TypeScript checks, GitHub Actions |
| Deployment | Azure deployment workflow and deploy/ configuration; not a claim of working hosting |

## Architecture and engineering decisions

```
Customer / Vendor / Staff interface
              |
        React + Inertia
              |
       Laravel controllers
              |
   Domain modules and shared contracts
      /          |             \
 Catalogue    Cart/Orders     Savings
                 |
              Payments ---- Paystack
                 |
   Database transactions + fulfilment services
```

- **Typed UI building blocks:** shared buttons, inputs, modals and product cards provide reusable interface patterns. See [Button.tsx](resources/js/Components/ui/Button.tsx) and [ProductCard.tsx](resources/js/Components/domain/catalog/ProductCard.tsx).
- **Stable checkout data:** the [CartCheckoutService](app/Modules/Cart/Services/CartCheckoutService.php) freezes a pending basket and address before payment, reducing inconsistency if the cart or price changes.
- **Asynchronous payment confirmation:** the [webhook processor](app/Modules/Payments/Actions/ProcessPaystackWebhook.php) records events and is designed to avoid duplicated payment effects. Correctness requires repeatable payment and webhook tests.
- **Separate product-plan accounting:** [SavingsGoalService](app/Modules/Savings/Services/SavingsGoalService.php) models plan-specific payments and progress.
- **Domain-oriented boundaries:** modules separate catalogue, cart, orders, savings, logistics, admin, authentication and shared responsibilities.

## Repository structure

```
app/
  Modules/                 Domain controllers, services, models, routes
  Shared/                  Contracts and enums
resources/js/
  Components/ui/           Reusable typed components
  Components/domain/       Domain-specific UI components
  Pages/                   Inertia views
  Layouts/                 Shared layouts
database/                  Migrations, factories, seeders
config/                    Application configuration
routes/                    Application routes
tests/                     Architecture and feature test source
docs/                      Product, design, deployment and security guides
.github/workflows/         CI and Azure deployment configuration
```

## Local development

These instructions reflect the available configuration files and scripts; a clean installation still needs verification. Use a new local database, not an existing or production database. Keep real credentials, customer identities and documents out of the repository.

Prerequisites: PHP 8.2+, Composer, Node.js 20+, npm and MariaDB/MySQL. Start the local database service and create a fresh development database. Configure the correct database engine, connection, app URL and local admin/vendor host names in the example environment file. The current example uses MariaDB; the CI file provisions PostgreSQL and Redis, so the supported CI database configuration requires reconciliation and testing.

```bash
git clone -b develop https://github.com/yusufdauda1017/FirstMarket.git
cd FirstMarket
composer install
npm ci
cp .env.example .env
php artisan key:generate
```

Windows PowerShell: use `Copy-Item .env.example .env`.

Set `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD` locally. Set `APP_URL`, `ADMIN_DOMAIN`, and `VENDOR_DOMAIN` consistently with your local hosts file and use an isolated, newly created development admin for seeding. Follow the configured portal-domain rules; don't disable them just to make the demo work. For payment demonstrations, use Paystack test keys and a test webhook endpoint, not live transactions.

Once the development database is configured:

```bash
php artisan migrate --seed
php artisan serve --port=8000
```

In a second terminal:

```bash
npm run dev
```

Use the configured local hostname on port 8000. Run the queue worker with `php artisan queue:work` only if the configured environment and demo workflow need it.

## Tests and development checks

Use a separate test database and verify its connection before running tests. Never point destructive tests at a live database.

```bash
composer test
npm run typecheck
npm run build
./vendor/bin/pint --test
./vendor/bin/phpstan analyse
```

On Windows, use the corresponding Composer vendor binaries. The repository contains test files for cart/checkout, authentication, administrative access, savings, logistics, payment handling and module boundaries. These files demonstrate intended verification coverage; there is no claim that all tests currently pass.

- [Checkout test](tests/Feature/Cart/CartCheckoutTest.php)
- [Goods settlement webhook test](tests/Feature/Logistics/GoodsSettlementWebhookTest.php)
- [Pay-on-delivery test](tests/Feature/Logistics/PayOnDeliveryTest.php)
- [CI workflow](.github/workflows/ci.yml)

## Suggested demo walkthrough

1. Browse catalogue and inspect a product.
2. Add it to a cart and review the shipping address and total.
3. Enter a test checkout, observe pending status, then test verified payment confirmation.
4. Follow a fictional order through vendor preparation and logistics.
5. Demonstrate a separate product-specific instalment plan with fictional data.
6. Review permissions with a test staff account.

Screenshots and a public sandbox demo will be added after verification. No actual payment or personal customer data is needed for review.

## Further documentation

- [Product requirements](docs/firstmaket_PRD_Laravel.md)
- [Database schema guide](docs/firstmaket-Database_Schema.md)
- [Development guidelines](docs/firstmaket_Developer_Guidelines.md)
- [Deployment guide](docs/firstmaket_Deployment_DevOps.md)
- [Security and compliance guide](docs/firstmaket_Security_Compliance.md)
- [Implementation plan](docs/firstmaket_Implementation_Plan.md)

Some documents describe earlier product decisions, including wallet-based checkout. The current source is authoritative; historic documents and the old roadmap should be updated or explicitly labelled during review.

**Limitations:** Deployment, security controls, live payment flows, mobile accessibility and complete test execution require independent verification. This is not presented as a production financial product. The Composer manifest labels the project proprietary; source visibility does not grant an open-source licence.
