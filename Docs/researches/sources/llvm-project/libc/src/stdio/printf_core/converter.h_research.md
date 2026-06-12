# Research: sources/llvm-project/libc/src/stdio/printf_core/converter.h

## Purpose
This printf-core header dispatches parsed printf format sections to the correct converter.

## Important APIs/Data Structures
- Template `convert`, optional modular float conversion, custom converter atlas hook, and conversion-name switch.
- Uses `printf_core::FormatSection` and writer abstractions where conversion output is involved.
- Is controlled by printf feature macros such as float, fixed-point, wide-character, strerror, write-int, or modular configuration.

## Control Flow
Writes raw text for non-conversions, switches on conversion name, calls the selected converter, or falls back to raw output for unknown conversions.

## Dependencies
It depends on nearby printf-core headers, LLVM libc support utilities, configuration macros, and type or numeric helpers needed by the conversion family.

## Integration Points
`printf_main` and public stdio printf wrappers depend on this header directly or indirectly. It is registered by `printf_core/CMakeLists.txt` as part of the printf converter and support libraries.

## Risks
Parser, converter, and feature-macro support must stay synchronized. Numeric conversion files carry precision, rounding, type-width, and target-ABI risks; dispatch and mapper files carry configuration and platform-selection risks.

## Test/Build Signals
Tests should cover the active feature combinations for `converter`, including disabled-feature builds, platform mapper selection, conversion output, error propagation, and all relevant writer modes.
