# Installation and Usage

This guide explains how to configure and run the Java Swing projects that use Microsoft SQL Server in this repository.

## 1. Prerequisites

- Java Development Kit (JDK) compatible with the selected project (check `pom.xml`).
- Apache Maven or a Maven-compatible IDE, such as Apache NetBeans.
- A running Microsoft SQL Server instance.
- SQL Server Management Studio (SSMS) or an equivalent tool for executing SQL scripts.

## 2. Database Setup

1. Connect to your SQL Server instance using SSMS or an equivalent tool.
2. Locate the provided `*.sql` scripts in the selected project directory and execute them in the required order to create the database, tables, and initial data, if available.
3. Create a SQL Server login and a corresponding database user with the necessary permissions, or use an existing authorized account. If using SQL Server Authentication, ensure that it is enabled.

## 3. Database Connection

Open `DBConnection.java` and update the connection settings to match your environment:

- Server name or IP address.
- Port or instance name.
- Database name.
- Username and password (if using SQL Server Authentication).

Example JDBC connection URL for a local SQL Server instance:

```text
jdbc:sqlserver://localhost:1433;databaseName=YOUR_DATABASE;encrypt=true;trustServerCertificate=true
```

Replace `YOUR_DATABASE` with the actual database name. Use `trustServerCertificate=true` only in a local development environment. Production environments should validate the server certificate.

> **Important:** Never commit real database credentials to GitHub.

## 4. Run the Application

1. Open the selected project directory in a Java/Maven-compatible IDE.
2. Allow Maven to download the required dependencies.
3. Verify the database connection settings.
4. Open and run `MainWindow.java` (using **Run File** in NetBeans), provided that it contains the project's `main()` method. Otherwise, run the configured main class.

## 5. Troubleshooting

| Problem | Recommended Solution |
|---|---|
| Compilation or execution failure | Check the JDK version, Java configuration in `pom.xml`, and Maven dependencies. |
| Unable to connect to SQL Server | Verify the SQL Server service, server name, instance, port, TCP/IP settings, and configuration in `DBConnection.java`. |
| Login failed | Verify the username, password, authentication mode, and database permissions. |
| Database does not exist | Verify the database name and ensure that the provided `*.sql` scripts have been executed. |
| Invalid object name / Invalid column name | Verify that the required tables and columns exist and that the application is connected to the correct database. |
| No suitable driver found | Check the JDBC driver dependency in `pom.xml` and reload Maven dependencies. |
| Main class not found | Verify the class containing `main()` and the project's main class configuration. |

If the problem persists, review the error messages in the IDE output window or console to identify the cause.

[Back to README](README.md)
