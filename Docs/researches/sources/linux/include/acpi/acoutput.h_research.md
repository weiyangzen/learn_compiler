# Research: sources/linux/include/acpi/acoutput.h

## Purpose
`acoutput.h` defines ACPICA debug layers, debug levels, module-name helpers, and logging/debug macros. It separates component filtering from severity/verbosity filtering and allows builds to compile out debug or even formatted error messages.

## Important APIs/data structures
Important component masks include `ACPI_UTILITIES`, `ACPI_HARDWARE`, `ACPI_EVENTS`, `ACPI_TABLES`, `ACPI_NAMESPACE`, `ACPI_PARSER`, `ACPI_DISPATCHER`, `ACPI_EXECUTER`, and `ACPI_RESOURCES`. Important debug level masks include `ACPI_LV_INIT`, `ACPI_LV_INFO`, `ACPI_LV_REPAIR`, `ACPI_LV_FUNCTIONS`, `ACPI_LV_IO`, `ACPI_LV_INTERRUPTS`, and verbose masks. User-facing macros include `ACPI_MODULE_NAME()`, `AE_INFO`, `ACPI_INFO()`, `ACPI_WARNING()`, `ACPI_EXCEPTION()`, `ACPI_ERROR()`, `ACPI_BIOS_*()`, and `ACPI_DEBUG_OBJECT()`.

## Control flow
The header controls logging through preprocessor branches. If `ACPI_NO_ERROR_MESSAGES` is set, message macros become empty. If `ACPI_DEBUG_OUTPUT` is set, additional function tracing and debug-print machinery is enabled; otherwise debug calls compile away or become stubs through later `acpixf.h` prototypes.

## Dependencies
The file depends on ACPICA integer types, debug defaults from configuration, and public output functions declared in `acpixf.h` such as `acpi_error`, `acpi_warning`, `acpi_debug_print`, and `acpi_ex_do_debug_object`. It also relies on optional compiler support for function-name macros.

## Integration points
All ACPICA modules use these macros for consistent diagnostics. Linux ACPI code indirectly benefits because formatted errors include the ACPICA module name and source line through `AE_INFO`, and runtime knobs such as `acpi_dbg_level` and `acpi_dbg_layer` from `acpixf.h` use these masks.

## Risks
Debug masks are global ABI-like constants for filtering; overlapping or changing bits can break existing debug controls. Macros that compile to nothing must not be used where expressions with side effects are required. `ACPI_ONCE()` uses a static char and is intentionally lightweight, but callers should understand it suppresses repeated diagnostics per call site.

## Test/build signals
Build both debug and non-debug configurations to ensure macros expand cleanly. Runtime signals include expected filtering by `acpi_dbg_level` and `acpi_dbg_layer`, correctly formatted `ACPI_ERROR`/`ACPI_WARNING` output, and absence of side-effect-dependent behavior when debug output is disabled.
