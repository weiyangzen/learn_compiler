# Research: sources/linux/tools/perf/util/print_binary.h

## Purpose
`print_binary.h` declares the callback-driven binary printing API and printable-array helper.

## Important APIs/Data Structures
- `enum binary_printer_ops` enumerates dump phases: data begin/end, line begin/end, address, numeric byte, numeric padding, separator, character byte, and character padding.
- `binary__fprintf_t` is the printer callback signature.
- `binary__fprintf()` writes to a caller-supplied `FILE *`.
- `print_binary()` is an inline stdout wrapper.
- `is_printable_array()` reports whether a NUL-terminated buffer is printable.

## Control Flow
Callers implement a callback for the operation enum and invoke `binary__fprintf()` or `print_binary()`. The implementation drives the callback sequence across the input buffer.

## Dependencies
- Standard `stddef.h` and `stdio.h`.

## Integration Points
- Shared utility for raw data dumps in perf reporting and scripting code.
- Keeps formatting policy in caller callbacks while centralizing line iteration.

## Risks
- Callback implementations must handle all enum values, including padding and sentinel values.
- The inline `print_binary()` always writes to stdout, which is not suitable for all UI contexts.

## Test/Build Signals
- Compile-time signal is straightforward inclusion by dump consumers.
- Unit tests can use a callback that records operation sequences for fixed input buffers.
