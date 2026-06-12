# Research: sources/linux/drivers/acpi/acpica/extrace.c

## Purpose
Implements interpreter execution tracing for AML methods and opcodes. It is a diagnostics feature that toggles ACPICA debug levels/layers around selected method executions and emits trace-point logs.

## Important APIs/Data Structures
- `acpi_ex_start_trace_method`, `acpi_ex_stop_trace_method`, `acpi_ex_start_trace_opcode`, and `acpi_ex_stop_trace_opcode` are the public hooks.
- `acpi_ex_interpreter_trace_enabled` centralizes filter evaluation using globals such as `acpi_gbl_trace_flags`, `acpi_gbl_trace_method_name`, and the file-local `acpi_gbl_trace_method_object`.
- `acpi_ex_trace_point` and `acpi_ex_trace_args` generate formatted trace output.

## Control Flow
Tracing is enabled only when `ACPI_TRACE_ENABLED` is set and any method-name filter matches the current method. Starting a method trace optionally resolves a normalized pathname, installs the current method object as the active traced method, saves the original global debug level/layer, overrides them with trace-specific settings, and emits a “begin” trace point. Stopping a method trace emits the matching “end” event, restores original debug settings if the current method was the traced one, and clears one-shot filters if configured. Opcode tracing is simpler: if tracing is enabled and the opcode flag is set, begin/end hooks emit trace points with AML addresses and opcode names. Argument tracing prints integers directly and strings via the common string-printer helper.

## Dependencies
Includes `accommon.h`, `acnamesp.h`, and `acinterp.h`. It depends on global ACPICA debug/trace state, namespace pathname helpers, and debug print macros. Full event-name formatting is compiled only with `ACPI_DEBUG_OUTPUT`.

## Integration Points
Hooked by interpreter method and opcode execution paths. It changes global debug settings while a traced method runs, so it affects logs emitted across many ACPICA subsystems during the trace window.

## Risks
The feature is globally stateful. Nested or concurrent traces could interact badly because only one `acpi_gbl_trace_method_object` is tracked. One-shot mode intentionally clears the method-name filter on stop, which is easy to misunderstand if logs disappear after the first hit. Debug-level overrides also mean tracing can unexpectedly increase log volume outside this file.

## Test/Build Signals
Compile-time variability around `ACPI_DEBUG_OUTPUT` is the main build signal. Runtime coverage should include global enable/disable, method-name filtering, one-shot traces, opcode tracing, and argument rendering for integer and string parameters.
