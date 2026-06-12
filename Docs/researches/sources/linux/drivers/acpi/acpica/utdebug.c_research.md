# Research: sources/linux/drivers/acpi/acpica/utdebug.c

## Purpose
`utdebug.c` implements ACPICA's debug print and trace infrastructure when `ACPI_DEBUG_OUTPUT` is enabled. It standardizes function-entry/exit tracing, thread-context change logging, and debug message formatting.

## Important APIs/data structures
- Stack/nesting tracking: `acpi_ut_init_stack_ptr_trace()` and `acpi_ut_track_stack_ptr()`.
- Formatted debug output: `acpi_debug_print()` and `acpi_debug_print_raw()`.
- Function tracing: `acpi_ut_trace()`, `acpi_ut_trace_ptr()`, `acpi_ut_trace_str()`, `acpi_ut_trace_u32()`, `acpi_ut_exit()`, `acpi_ut_status_exit()`, `acpi_ut_value_exit()`, `acpi_ut_ptr_exit()`, `acpi_ut_str_exit()`.
- Execution trace bridge: `acpi_trace_point()`.
- State is kept in globals such as `acpi_gbl_previous_thread_id`, `acpi_gbl_nesting_level`, `acpi_gbl_deepest_nesting`, and the saved stack-pointer globals.

## Control flow
Debug printing always starts with `ACPI_IS_DEBUG_ENABLED()` checks. `acpi_debug_print()` also detects thread switches through `acpi_os_get_thread_id()` and optionally logs a context-switch banner. It then emits a prefix containing module, line, and function name, with richer thread/nesting formatting in `ACPI_APPLICATION` builds.

Entry trace helpers increment nesting level and update lowest-stack/deepest-nesting statistics before optionally printing the trace line. Exit helpers optionally print formatted return information and then decrement nesting if nonzero. `acpi_trace_point()` forwards interpreter execution traces to `acpi_ex_trace_point()` and optionally to the system tracer hook.

## Dependencies
- Compiled only under `ACPI_DEBUG_OUTPUT`.
- Includes `acinterp.h` for interpreter trace integration.
- Depends on OSL services for printing and thread IDs.
- Uses `acpi_format_exception()` for status-oriented exit tracing.

## Integration points
This file underlies ACPICA's pervasive tracing macros, so many other modules depend on it indirectly for diagnostics. `acpi_trace_point()` also links the interpreter to optional external tracing infrastructure via `acpi_os_trace_point()`.

## Risks
- Nesting depth is thread-relative but stored globally; the source comments note that in multithreaded use the level gets reset on context switches and is mainly meaningful in single-threaded traces.
- Stack-pointer tracking intentionally takes the address of a local variable and stores it for comparison; compiler warnings are suppressed explicitly, so the code depends on a very particular diagnostic understanding rather than strict lifetime safety.
- When `ACPI_DEBUG_OUTPUT` is off, this entire diagnostic surface disappears, so callers relying on logs for behavior confirmation must be aware of build configuration.

## Test/build signals
The strongest build signal is the `#ifdef ACPI_DEBUG_OUTPUT` gate. Exported symbols (`acpi_debug_print`, `acpi_debug_print_raw`, trace helpers) indicate broad reuse. Runtime confirmation comes from trace banners, module/line/function prefixes, deepest-nesting counters, and optional system-tracer callbacks.
