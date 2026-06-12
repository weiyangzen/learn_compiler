# Research: sources/llvm-project/libc/src/stdio/printf_core/fixed_converter.h

## Purpose
This printf-core header implements fixed-point printf conversions when fixed-point support is enabled.

## Important APIs/Data Structures
- Template `convert_fixed`, `FXBits`, `FXRep`, decimal digit buffers, rounding helpers, and `%r/%R/%k/%K` handling.
- Uses `printf_core::FormatSection` and writer abstractions where conversion output is involved.
- Is controlled by printf feature macros such as float, fixed-point, wide-character, strerror, write-int, or modular configuration.

## Control Flow
Extracts fixed-point components, generates decimal digits, rounds to precision, applies signs/padding, and writes through the printf writer.

## Dependencies
It depends on nearby printf-core headers, LLVM libc support utilities, configuration macros, and type or numeric helpers needed by the conversion family.

## Integration Points
`printf_main` and public stdio printf wrappers depend on this header directly or indirectly. It is registered by `printf_core/CMakeLists.txt` as part of the printf converter and support libraries.

## Risks
Parser, converter, and feature-macro support must stay synchronized. Numeric conversion files carry precision, rounding, type-width, and target-ABI risks; dispatch and mapper files carry configuration and platform-selection risks.

## Test/Build Signals
Tests should cover the active feature combinations for `fixed_converter`, including disabled-feature builds, platform mapper selection, conversion output, error propagation, and all relevant writer modes.
