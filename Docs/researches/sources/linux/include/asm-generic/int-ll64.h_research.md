# Research: sources/linux/include/asm-generic/int-ll64.h

## Purpose
Defines generic fixed-width integer typedefs for the `long long` 64-bit ABI model.

## Important APIs/Data Structures
- Macros and aliases: `S8_C(x)`, `U8_C(x)`, `S16_C(x)`, `U16_C(x)`, `S32_C(x)`, `U32_C(x)`, `S64_C(x)`, `U64_C(x)`, `S8_C(x)`, `U8_C(x)`, `S16_C(x)`, `U16_C(x)`, `S32_C(x)`, `U32_C(x)`, `S64_C(x)`, `U64_C(x)`.
- Data declarations: 8 typedef declaration(s).

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation.

## Dependencies
- Includes: `<uapi/asm-generic/int-ll64.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through macro aliases consumed by generic kernel headers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Many symbols are macro-selected, so include order and architecture override timing can silently change semantics without producing local compile errors.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
