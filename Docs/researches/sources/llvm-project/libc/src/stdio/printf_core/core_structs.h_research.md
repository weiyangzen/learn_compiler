# Research: sources/llvm-project/libc/src/stdio/printf_core/core_structs.h

## Purpose
This printf-core header defines the core parser/converter structures and internal printf error codes.

## Important APIs/Data Structures
- `LengthModifier`, `LengthSpec`, `FormatFlags`, `FormatSection`, `TypeDesc`, and negative error constants such as `OVERFLOW_ERROR`.
- Uses `printf_core::FormatSection` and writer abstractions where conversion output is involved.
- Is controlled by printf feature macros such as float, fixed-point, wide-character, strerror, write-int, or modular configuration.

## Control Flow
Mostly declarative; test equality and constexpr type classification are the active logic.

## Dependencies
It depends on nearby printf-core headers, LLVM libc support utilities, configuration macros, and type or numeric helpers needed by the conversion family.

## Integration Points
`printf_main` and public stdio printf wrappers depend on this header directly or indirectly. It is registered by `printf_core/CMakeLists.txt` as part of the printf converter and support libraries.

## Risks
Parser, converter, and feature-macro support must stay synchronized. Numeric conversion files carry precision, rounding, type-width, and target-ABI risks; dispatch and mapper files carry configuration and platform-selection risks.

## Test/Build Signals
Tests should cover the active feature combinations for `core_structs`, including disabled-feature builds, platform mapper selection, conversion output, error propagation, and all relevant writer modes.
