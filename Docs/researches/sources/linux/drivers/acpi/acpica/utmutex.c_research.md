# Research: sources/linux/drivers/acpi/acpica/utmutex.c

## Purpose
This file owns ACPICA's internal mutex lifecycle and the common acquire/release path for predefined subsystem mutexes. It centralizes creation of mutexes, spinlocks, and the namespace reader/writer lock so the rest of ACPICA can rely on a consistent locking substrate.

## Important APIs/Data Structures
The main APIs are `acpi_ut_mutex_initialize()`, `acpi_ut_mutex_terminate()`, `acpi_ut_acquire_mutex()`, and `acpi_ut_release_mutex()`. The implementation revolves around the global `acpi_gbl_mutex_info[]` table, which stores each mutex handle plus the current owner thread ID and usage count.

## Control Flow
Initialization loops over every predefined ACPICA mutex and creates the OS mutex backing it, then allocates additional locks for GPE handling, hardware access, reference counting, `_OSI`, and namespace read/write protection. Acquire/release paths validate the mutex ID, optionally enforce ordering rules under `ACPI_MUTEX_DEBUG`, call the OSL mutex primitive, and update thread ownership metadata around the OS-level lock state.

## Dependencies
The code depends on ACPICA global mutex metadata, OSL lock/mutex creation APIs, thread-ID queries, and namespace RW-lock helpers. Debug-only paths also depend on mutex-name lookup and ACPICA error-reporting macros.

## Integration Points
Every internal ACPICA subsystem that uses `ACPI_MTX_*` routes through this file, making it a cross-cutting dependency for namespace, caches, memory tracking, interface management, and event code. The `_OSI` mutex and namespace RW lock also connect this file directly to `utosi` and namespace traversal logic.

## Risks
Incorrect ownership bookkeeping would produce false deadlock diagnostics or missed misuse detection under debug builds. Termination order matters because ACPICA tears down higher-level services before finally deleting OS mutexes and locks here.

## Test/Build Signals
Useful signals are successful full initialization/termination, correct rejection of bad mutex IDs, expected `AE_ALREADY_ACQUIRED` or deadlock diagnostics under `ACPI_MUTEX_DEBUG`, and proper owner clearing on release. The file's behavior is especially important in stress tests that acquire multiple ACPICA mutex classes in nested order.
