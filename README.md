# GYM System Management Application

A C# WinForms desktop application for managing a gym: client management, subscriptions, human resources, and user authentication, organized in a layered (UI / Business / Data Access) architecture.

> 🗄️ **Archived legacy project.** This is an early academic WinForms project, kept for history. The modern, actively maintained gym platform is **[gym-management-system](https://github.com/tahadeab/gym-management-system)** (React · TypeScript · tRPC · Drizzle · Electron/PWA).

## Download

- **Ready-to-run project bundle:** [GymSystem v1.0.0 ZIP](https://github.com/tahadeab/gymsystem/releases/latest) — the complete project archive is attached to Releases instead of being stored in Git history.
- Source code is in this repository; compiled `bin/` and `obj/` outputs are not committed.

## Features

- **User Authentication** — login system for different user roles.
- **Client Management** — add, view, update, and delete client information.
- **Subscription Management** — subscription types, renewals, and payments.
- **Human Resources** — staff information and roles.
- **Data Access Layer** — organized database handling.
- **Business Logic Layer** — business rules separated from data access.

## Technologies Used

- **C#** — application logic.
- **Windows Forms (WinForms)** — desktop UI.
- **SQL Server** — database storage (database setup required).

## Getting Started

### Prerequisites

- Visual Studio 2019 or newer
- .NET Framework 4.7.2 (or the version targeted by the project)
- SQL Server Management Studio (or any compatible database client)

### Installation

1. Clone the repository (or download the [release bundle](https://github.com/tahadeab/gymsystem/releases/latest)):
   ```bash
   git clone https://github.com/tahadeab/gymsystem.git
   ```
2. Open `GymSystemFinalProject.sln` in Visual Studio.
3. Configure the database connection:
   - Open `App.config`.
   - Update the connection string in `<connectionStrings>` to point to your SQL Server database.
   - The schema is described in `GYMsystem analysis.pdf` and the Arabic documentation PDF.
4. Restore NuGet packages if prompted.
5. Build the solution (`Ctrl+Shift+B`) and run with `F5`.

## Project Structure

- `BusinessLayer_FinalProject/` — business logic and rules.
- `Clients/` — client management forms.
- `DataAcciss_GymSystem/` — data access layer and database interactions.
- `GloabalClasses/` — shared classes and utilities.
- `HumanResorcies/` — human resources forms.
- `LogIn/` — authentication forms.
- `Resources/` — application resources.
- `Subscribtions/` — subscriptions forms.
- `Users/` — user management.
- `App.config` — application configuration, including the connection string.
- `Form1.cs`, `Form1.Designer.cs`, `Form1.resx` — main form.
- `GYMsystem analysis.pdf` and the Arabic documentation PDF — design and analysis documents.
- `Program.cs` — entry point.
- `GymSystemFinalProject.csproj` / `.sln` — project and solution files.

## Usage

1. Run the app from Visual Studio (`F5`).
2. Log in through the login screen.
3. Use the Clients, Subscriptions, HR, and Users modules.

## License

MIT — see [LICENSE](LICENSE).

## Contact

Taha Dhiab — tahadeab60@gmail.com
