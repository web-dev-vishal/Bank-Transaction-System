# Backend Ledger System

A double-entry ledger system built with Node.js, Express, and MongoDB for managing user accounts and financial transactions.

## Features

- User authentication (register, login, logout) with JWT
- Account management with multi-currency support
- Double-entry ledger system for accurate transaction tracking
- Immutable ledger entries for audit compliance
- Idempotent transaction processing
- Account balance calculation from ledger entries
- System user for initial fund allocation
- Email notifications via Nodemailer

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js v5
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcryptjs
- **Email**: Nodemailer

## Project Structure

```
backend-ledger/
├── src/
│   ├── app.js                 # Express app configuration
│   ├── config/
│   │   └── db.js              # MongoDB connection
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── account.controller.js
│   │   └── transaction.controller.js
│   ├── middleware/
│   │   └── auth.middleware.js
│   ├── models/
│   │   ├── user.model.js
│   │   ├── account.model.js
│   │   ├── transaction.model.js
│   │   ├── ledger.model.js
│   │   └── blackList.model.js
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── account.routes.js
│   │   └── transaction.routes.js
│   └── services/
│       └── email.service.js
├── server.js                  # Entry point
├── package.json
└── .env                       # Environment variables
```

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd backend-ledger
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file based on `.env.example`:
```bash
cp .env.example .env
```

4. Configure environment variables in `.env`:
```env
MONGO_URI=mongodb://localhost:27017/ledger
JWT_SECRET=your_jwt_secret_key
REFRESH_TOKEN=your_refresh_token_secret
CLIENT_ID=your_oauth_client_id
CLIENT_SECRET=your_oauth_client_secret
EMAIL_USER=your_email@example.com
```

## Running the Application

Development mode with auto-reload:
```bash
npm run dev
```

Production mode:
```bash
npm start
```

The server will start on `http://localhost:3000`

## API Endpoints

### Authentication

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/register` | Register a new user | No |
| POST | `/api/auth/login` | Login user | No |
| POST | `/api/auth/logout` | Logout user | No |

### Accounts

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/accounts/` | Create a new account | Yes |
| GET | `/api/accounts/` | Get all user accounts | Yes |
| GET | `/api/accounts/balance/:accountId` | Get account balance | Yes |

### Transactions

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/transactions/` | Create a transaction | Yes |
| POST | `/api/transactions/system/initial-funds` | Create initial funds (system user only) | Yes (System User) |

## Data Models

### User
- Email (unique, validated)
- Name
- Password (hashed with bcrypt)
- System user flag
- Timestamps

### Account
- User reference
- Status (ACTIVE, FROZEN, CLOSED)
- Currency (default: INR)
- Timestamps

### Transaction
- From account
- To account
- Amount
- Status (PENDING, COMPLETED, FAILED, REVERSED)
- Idempotency key (unique)
- Timestamps

### Ledger
- Account reference
- Amount
- Transaction reference
- Type (CREDIT, DEBIT)
- **Immutable** - Cannot be modified or deleted

## Key Features

### Double-Entry Ledger System
Every transaction creates two ledger entries:
- DEBIT entry for the sender account
- CREDIT entry for the receiver account

### Immutable Ledger
Ledger entries cannot be modified or deleted after creation, ensuring audit trail integrity.

### Balance Calculation
Account balances are calculated in real-time by aggregating ledger entries:
```
Balance = Total Credits - Total Debits
```

### Idempotent Transactions
Each transaction requires a unique idempotency key to prevent duplicate processing.

### Account Status Management
Accounts can be in three states:
- **ACTIVE**: Normal operations allowed
- **FROZEN**: Temporarily suspended
- **CLOSED**: Permanently closed

## Security

- Passwords are hashed using bcryptjs with salt rounds of 10
- JWT-based authentication for protected routes
- Cookie-based token storage
- Email validation with regex pattern
- Minimum password length of 6 characters

## Development

The project uses:
- **nodemon** for development auto-reload
- **dotenv** for environment variable management
- **Mongoose** for MongoDB object modeling

## License

ISC

## Author

[Author information not provided]