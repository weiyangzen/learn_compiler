# Research: sources/linux/tools/perf/util/print_binary.c

## Purpose
`print_binary.c` provides generic binary dump iteration and printable-string detection helpers for perf output.

## Important APIs/Data Structures
- `binary__fprintf()` walks binary data and delegates all output decisions to a `binary__fprintf_t` printer callback.
- `is_printable_array()` checks whether a NUL-terminated byte array contains only printable or whitespace characters.
- `enum binary_printer_ops` is declared in the header and drives callback state transitions.

## Control Flow
`binary__fprintf()` rounds `bytes_per_line` up to a power of two, emits a data-begin callback, starts a line at each aligned offset, emits numeric bytes, pads incomplete lines, emits a separator, emits printable-character callbacks for that line, pads character columns, ends the line, and finally emits data-end. `is_printable_array()` verifies non-null input, terminal NUL, and printable/space characters before the terminator.

## Dependencies
- `print_binary.h` for callback types and operation enum.
- Linux `roundup_pow_of_two()` and character classification helpers.

## Integration Points
- Used by perf display code that wants consistent hex/ascii dumping without hard-coding formatting in this file.
- The callback interface lets callers choose plain text, annotated, or context-aware rendering.

## Risks
- `roundup_pow_of_two(0)` behavior is unsafe for a zero `bytes_per_line`; callers should pass a positive value.
- The separator callback return value is not added to `printed`, unlike the other callbacks.
- Callback `val` is unsigned, but some operations pass `-1`, relying on callback interpretation.

## Test/Build Signals
- Tests should cover exact and partial lines, non-power-of-two line widths, null printer, printable and non-printable arrays, and printed-count accounting.
- Build is lightweight and depends only on kernel-style helper headers.
