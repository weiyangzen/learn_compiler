# Research: sources/llvm-project/libc/src/time/strftime_core/core_structs.h

## Purpose
Defines the shared `strftime_core` parse/conversion contract: `FormatSection` carries raw text or one parsed conversion, `FormatFlags` carries strftime-specific flag bits, and `RET_IF_RESULT_NEGATIVE`/`WRITE_OK` standardize writer error propagation.

## Important APIs/Data Structures
`ConvModifier`, `FormatFlags`, `FormatSection`, `RET_IF_RESULT_NEGATIVE`, and `WRITE_OK` are the key data surfaces. `FormatSection` stores `has_conv`, `raw_string`, `flags`, `modifier`, `conv_name`, and `min_width`.

## Control Flow
The header has no runtime loop; parser code fills `FormatSection`, converter code consumes it, and each writer call can early-return via the macro when the writer reports a negative result.

## Dependencies
Direct includes are `hdr/stdint_proxy.h`, `hdr/types/struct_tm.h`, `src/__support/CPP/string_view.h`.

## Integration Points
Integrated by nearby libc entrypoints and build targets that include `sources/llvm-project/libc/src/time/strftime_core/core_structs.h`; callers rely on the declared namespace/API contract rather than a standalone executable.

## Risks
The macro is statement-like and can surprise callers if used without block awareness. Flags intentionally differ from printf flags, so reuse with printf structures would be incorrect.

## Test/Build Signals
Build signals are successful compilation of targets including `sources/llvm-project/libc/src/time/strftime_core/core_structs.h` and focused libc tests that exercise the covered API paths and edge cases.
