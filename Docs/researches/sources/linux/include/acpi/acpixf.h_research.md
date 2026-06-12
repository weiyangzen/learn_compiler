# Research: sources/linux/include/acpi/acpixf.h

## Purpose
`acpixf.h` is the public external interface for ACPICA. It declares runtime configuration globals, versioning, conditional stub macros, and the public functions for initialization, table management, namespace walking, object evaluation, handlers, global lock, events, resources, hardware access, sleep/wake, timers, logging, and debugger integration.

## Important APIs/data structures
Key definitions include `ACPI_CA_VERSION`, `ACPI_GLOBAL`, `ACPI_INIT_GLOBAL`, `ACPI_EXTERNAL_RETURN_*`, `ACPI_HW_DEPENDENT_RETURN_*`, `ACPI_MSG_DEPENDENT_RETURN_VOID`, and `ACPI_DBG_DEPENDENT_RETURN_VOID`. Important globals include interpreter compatibility toggles, table-validation flags, FADT address policy flags, debug masks, trace settings, `acpi_gbl_FADT`, `acpi_current_gpe_count`, and `acpi_gbl_system_awake_and_running`. Major API groups include `acpi_initialize_*`, `acpi_get_table*`, `acpi_walk_namespace()`, `acpi_evaluate_object*()`, handler install/remove functions, GPE/fixed-event functions, resource conversion/walking functions, `acpi_read()`/`acpi_write()`, sleep-state functions, timer functions, and logging/debug functions.

## Control flow
Consumers initialize ACPICA through `acpi_initialize_tables()`, `acpi_initialize_subsystem()`, `acpi_enable_subsystem()`, and `acpi_initialize_objects()`. They then load or query tables, walk namespace objects, evaluate AML methods, install handlers, process resources/events, and later terminate through `acpi_terminate()`. Preprocessor gates turn unsupported hardware, application, debugger, message, or debug interfaces into inline stubs.

## Dependencies
The header includes `acconfig.h`, `actypes.h`, `actbl.h`, and `acbuffer.h`; it also depends on exception codes from `acexcep.h` and debug constants from `acoutput.h` when reached through `acpi.h`. Many declarations use resource types from `acrestyp.h` even though the umbrella include ensures availability.

## Integration points
This is the API boundary used by Linux ACPI core and drivers to call ACPICA. It connects table discovery, namespace evaluation, ACPI event delivery, resource parsing, GPE/fixed-event hardware handling, ACPI sleep transitions, debug/logging, and global runtime policy into one interface.

## Risks
Global runtime flags affect platform compatibility and can change AML behavior, table selection, FADT address policy, and diagnostics. Stub macros can hide unavailable functionality at compile time, so callers must handle successful no-ops or `AE_NOT_CONFIGURED` returns. Public prototypes are ABI-like within the tree; signature changes ripple widely.

## Test/build signals
Compile with normal, reduced-hardware, no-error-message, debug-output, application, and debugger combinations to exercise stub generation. Runtime signals include successful ACPICA initialization, table get/put balance, namespace walks, object evaluation, handler registration/removal, resource walking, sleep transitions, and expected debug/error output.
