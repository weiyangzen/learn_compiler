# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/format-implementation.h

## Purpose

`format-implementation.h` implements the out-of-line template logic for `FormatControl`, turning Fortran FORMAT strings or descriptor-backed character arrays into data edit descriptors while applying control edits and emitting literals.

## Important APIs/Data Structures

- `FormatControl<CONTEXT>` constructor handles raw format strings or descriptor-backed character arrays.
- `GetIntField`, `CueUpNextDataEdit`, `GetNextDataEdit`, and `Finish` implement parsing.
- Helper routines `RelativeTabbing`, `AbsoluteTabbing`, and `HandleControl` apply positioning and mutable mode changes.
- `DataEdit` carries parsed descriptor, repeat, width, digits, exponent digits, modes, DT iotype, and v_list data.

## Control Flow

Construction normalizes descriptor-backed formats and initializes the repetition stack. Parsing skips blanks and separators, handles repetition counts and nested parentheses, applies control descriptors like BN/BZ/DC/DP/R*/S*/T*/X/LZ, emits quoted and Hollerith literals on output, advances input positions for literals on input, and returns the next data edit with bounded repeat. `Finish` consumes remaining control/literal effects and frees temporary concatenated format storage.

## Dependencies

It depends on encoded emission, format declarations, I/O statement context classes, memory helpers, decimal rounding, runtime main environment defaults, UTF measurement, and common formatting utilities.

## Integration Points

Formatted internal, external, and child I/O statement states instantiate `FormatControl`. The parser directly calls context methods for record advancement, error reporting, mutable modes, and byte positioning.

## Risks

FORMAT parsing is stateful and standard-sensitive. Unlimited repetition, reversion points, nested stack height, UTF-8 tabbing, DT descriptors, and error recovery are easy to regress. Descriptor-backed noncontiguous formats require temporary allocation and cleanup.

## Test/Build Signals

Tests should cover nested repetitions, unlimited formats, colon termination, quoted literals, Hollerith, tabbing in UTF-8 and internal wide-character I/O, mutable control modes, DT iotype/v_list, malformed formats, and final literal emission.
