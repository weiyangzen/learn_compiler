# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dml_logger.h

## Purpose
This header defines the small logging shim used by DML files. It maps DML-local logging names to the AMD DC logging infrastructure through the `mode_lib->logger` object.

## Important APIs/Data Structures
- `DC_LOGGER` expands to `mode_lib->logger`.
- `dml_print(str, ...)` expands to `DC_LOG_DML(str, ##__VA_ARGS__)`.
- `DTRACE(str, ...)` is an alias-style macro that also expands to `DC_LOG_DML(str, ##__VA_ARGS__)`.
- The header does not declare data structures.

## Control Flow
There is no function control flow. Any scope that uses these macros must have a variable named `mode_lib` visible when `DC_LOG_DML` resolves `DC_LOGGER`.

## Dependencies
- Depends on the external `DC_LOG_DML` macro and a visible `mode_lib` pointer with a `logger` member.
- Usually included after or alongside `display_mode_lib.h` through DML source files.

## Integration Points
- Used by `display_rq_dlg_helpers.c`, `dml1_display_rq_dlg_calc.c`, and `display_mode_vba.c` for debug and trace logging.
- Provides a common local name for DML code copied from spreadsheet/hardware-origin implementations.

## Risks
- The macros rely on an implicit local variable name. Using them outside a function with `mode_lib` in scope causes compile errors.
- Because these are macros, arguments may be evaluated in macro context and are not type-checked beyond the underlying format string handling.
- Heavy tracing can produce large logs in multi-pipe calculations.

## Test/Build Signals
- Compilation of DML files using `dml_print()` or `DTRACE()` validates that `mode_lib` and `DC_LOG_DML` are visible.
- Runtime debug output should appear under the DC DML logging category when enabled.
