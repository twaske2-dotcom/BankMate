# BANKMATE – PERSONAL BANKING APP
## Modern Personal Banking Android Application

---

## 1. Project Overview

BankMate is a modern personal banking Android application developed using **Kotlin and XML** in **Android Studio**.

The application provides basic banking services such as **Account Details, Fund Transfer, Transaction History and Transaction Notifications** through a clean, premium and user-friendly fintech interface.

The project demonstrates important Android development concepts including **Activities, Fragments, Explicit Intents, RecyclerView, Notifications, Input Validation and Activity Lifecycle methods**.

> ⚠️ **Disclaimer:** This application is developed for academic and educational purposes. It simulates banking transactions and does not process real money transfers or connect to any real banking system.

---

## 2. Project Features

### A. Account Dashboard

- Customer Name Display
- Masked Account Number
- Available Balance
- Banking Service Navigation
- Premium Card-Based Interface

### B. Account Details

- Customer Name
- Account Number
- Account Type
- Available Balance

### C. Fund Transfer

- Beneficiary Name Input
- Account Number Input
- Transfer Amount Input
- IMPS, NEFT and UPI Selection
- Input Validation
- Sufficient Balance Check
- Balance Deduction after Transfer
- Transfer Confirmation

### D. Transaction Details

- Transaction Success Message
- Beneficiary Details
- Transfer Amount and Mode
- Transaction Status
- Done Button

### E. Transaction History

- Transaction Records (RecyclerView)
- Amount, Mode and Status
- Transaction Cards

### F. Notifications

- Transaction Success Notification
- NotificationManager and NotificationChannel
- Android 13+ Notification Permission Handling

### G. Activity Lifecycle

- `onCreate()`, `onStart()`, `onResume()`, `onPause()`, `onStop()`, `onDestroy()`
- Lifecycle Monitoring in Logcat

---

## 3. Technology Stack

### Frontend

- Kotlin
- XML Layouts
- Material Components
- CardView
- RecyclerView
- ConstraintLayout

### Android Components

- Activities
- Fragments (AndroidX Fragment KTX)
- Explicit Intents and Intent Extras
- NotificationManager
- NotificationChannel
- Logcat

### Data

- In-Memory Account Repository (Kotlin `object`)

### Development Tools

- Android Studio
- Android SDK (Min SDK 24, Target SDK 34)
- Gradle (Kotlin DSL)
- Git
- GitHub

---

## 4. Project Architecture

The application uses an **Activity + Fragment-based** architecture.

```text
                    BANKMATE APP
                         |
                         v
                    MainActivity
                  (Account Dashboard)
                         |
        +----------------+----------------+
        |                |                |
        v                v                v
 AccountDetails     FundTransfer    TransactionHistory
    Fragment          Fragment          Fragment
                         |                |
                         |                v
                         |        TransactionAdapter
                         |          (RecyclerView)
                         v
                 Input Validation
                         |
                         v
                AccountRepository
           (Balance Check and Deduction)
                         |
                         v
                  Explicit Intent
                  (Intent Extras)
                         |
                         v
                TransactionActivity
                         |
                         v
              Success Notification
         (NotificationManager + Channel)
```

---

## 5. Complete Project Structure

Launcher icons and drawables are not listed.

```text
BankMate/
│
├── .gitignore
├── build.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
├── local.properties
├── README.md
├── settings.gradle.kts
├── .idea/
│   ├── .gitignore
│   ├── AndroidProjectSystem.xml
│   ├── compiler.xml
│   ├── deploymentTargetSelector.xml
│   ├── gradle.xml
│   ├── markdown.xml
│   ├── migrations.xml
│   ├── misc.xml
│   ├── runConfigurations.xml
│   ├── vcs.xml
│   └── caches/
│       └── deviceStreaming.xml
│
├── app/
│   ├── build.gradle.kts
│   ├── proguard-rules.pro
│   └── src/
│       └── main/
│           ├── AndroidManifest.xml
│           ├── java/
│           │   └── com/
│           │       └── example/
│           │           └── bankmate/
│           │               ├── MainActivity.kt
│           │               ├── TransactionActivity.kt
│           │               ├── adapter/
│           │               │   └── TransactionAdapter.kt
│           │               │
│           │               ├── fragments/
│           │               │   ├── AccountDetailsFragment.kt
│           │               │   ├── FundTransferFragment.kt
│           │               │   └── TransactionHistoryFragment.kt
│           │               │
│           │               └── model/
│           │                   ├── AccountRepository.kt
│           │                   └── Transaction.kt
│           │
│           └── res/
│               ├── layout/
│               │   ├── activity_main.xml
│               │   ├── activity_transaction.xml
│               │   ├── fragment_account_details.xml
│               │   ├── fragment_fund_transfer.xml
│               │   ├── fragment_transaction_history.xml
│               │   └── item_transaction.xml
│               │
│               └── values/
│                   ├── colors.xml
│                   ├── strings.xml
│                   └── themes.xml
│
└── gradle/
    └── wrapper/
        └── gradle-wrapper.properties
```

---

## 6. Prerequisites

### Required Software

- Android Studio
- Android SDK (API 24 or higher)
- Java JDK 17
- Git

---

## 7. Setup and Run

### Step 1: Clone the Repository

```bash
git clone https://github.com/twaske2-dotcom/BankMate.git
```

### Step 2: Open in Android Studio

Open the `BankMate` folder in Android Studio and let Gradle sync.

### Step 3: Run Application

Run the app on an emulator or Android device (Android 7.0 or higher).

### Step 4: Build APK

**Windows:**

```powershell
.\gradlew.bat assembleDebug
```

**Linux/macOS:**

```bash
./gradlew assembleDebug
```

### APK Output

```text
app/build/outputs/apk/debug/app-debug.apk
```

---

## 8. Application Workflow

1. The user opens BankMate and views the **Account Dashboard**.
2. The user opens **Account Details** to view account information.
3. The user opens **Fund Transfer** and enters the beneficiary name, account number, amount and transfer mode.
4. The application **validates** the input and checks the available balance.
5. An **Explicit Intent** opens `TransactionActivity` with the transfer details.
6. `TransactionActivity` shows the transaction details and status.
7. A **notification** is shown after the successful simulated transaction.
8. The user taps **Done** to return.

---

## 9. Input Validation

The Fund Transfer screen checks that:

- Beneficiary name is not empty
- Account number is not empty
- Transfer amount is entered and valid
- Transfer amount is greater than zero
- Transfer amount is not more than the available balance
- Transfer mode is selected

If the input is invalid, an appropriate error message is shown.

---

## 10. Intent Implementation

BankMate uses an **Explicit Intent** to open `TransactionActivity` and passes transaction data using Intent Extras.

```kotlin
val intent = Intent(requireContext(), TransactionActivity::class.java)
intent.putExtra("beneficiary", beneficiary.text.toString())
intent.putExtra("account", account.text.toString())
intent.putExtra("amount", amount.text.toString())
intent.putExtra("mode", mode)
startActivity(intent)
```

---

## 11. Notification Implementation

### Notification Features

- `NotificationManager`
- `NotificationChannel`
- `POST_NOTIFICATIONS` permission handling (Android 13+)
- Transaction success message

### Example Notification

```text
BankMate
Transaction successful
```

---

## 12. Activity Lifecycle

Lifecycle messages are written to **Logcat** using `Log.d()`.

```kotlin
Log.d("BankMate", "onResume called")
```

This shows how an Android Activity behaves during different stages of its execution.

---

## 13. Future Enhancements

- User Login with PIN / Biometric Authentication
- Room Database for Saving Transactions
- Real Bank API Integration (Sandbox)
- QR Code UPI Payments
- Account Statement PDF Export
- Dark Mode

---

## 14. Conclusion

BankMate is a modern personal banking Android application that demonstrates account management, fund transfer, transaction history and notifications in a clean fintech interface.

The project combines Kotlin, XML, Fragments, Explicit Intents, RecyclerView and Android Notifications to show core Android development concepts in a real-world banking scenario.

---

## Author

**Tejas Sunil Waske** – MCA, Jain University, Bangalore

---

**END OF README**
