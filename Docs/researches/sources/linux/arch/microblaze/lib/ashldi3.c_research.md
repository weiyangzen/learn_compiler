# Research: sources/linux/arch/microblaze/lib/ashldi3.c

## Purpose
Implements 64-bit left shift for environments where the compiler expects libgcc-style helper calls.

## Important APIs/Data Structures
Defines `long long __ashldi3(long long u, word_type b)` and uses the `DWunion` layout from `libgcc.h` to split 64-bit values into 32-bit halves.

## Control Flow
The helper branches on whether the shift count is at least one word. Large shifts move the low word into the high word and zero the low word; smaller shifts combine shifted high/low parts with carry-over from the low word.

## Dependencies
Depends on `libgcc.h` word-size unions and exports the symbol with `EXPORT_SYMBOL()`.

## Integration Points
Used by compiler-generated code and exported for module use through the architecture symbol surface.

## Risks
These helpers are ABI glue; incorrect bit handling would silently corrupt 64-bit arithmetic in kernel code on 32-bit MicroBlaze.

## Test/Build Signals
Build signal is the exported `__ashldi3` symbol.
