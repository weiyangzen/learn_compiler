# Research: sources/linux/arch/arm/include/asm/fncpy.h

## Purpose
Function body into special memory.

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_FNCPY_H`, `FNCPY_ALIGN`, `fncpy`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.

## Dependencies
- Direct includes are `linux/types.h`, `linux/string.h`, `asm/bug.h`, `asm/cacheflush.h`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- This file does not expose a conventional self-named include guard, so safe inclusion depends more on include discipline and the surrounding build context.
- Compile-time or debug-oriented safety markers present here include `BUG`.
