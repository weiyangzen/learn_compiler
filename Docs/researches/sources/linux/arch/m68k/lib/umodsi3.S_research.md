# Research: sources/linux/arch/m68k/lib/umodsi3.S

## Purpose
This file implements the exported `__umodsi3` helper for 32-bit unsigned remainder on m68k, complementing `__udivsi3` and providing a libgcc-style runtime primitive inside the kernel.

## Important APIs/Data Structures
The public API is `__umodsi3`, exported with `EXPORT_SYMBOL`. Internally it reuses the same symbol/register-prefix compatibility macros as `udivsi3.S`. The helper depends on `__udivsi3` to compute the quotient and, on non-ColdFire systems, on `__mulsi3` to reconstruct `(a / b) * b`.

## Control Flow
The routine loads divisor and dividend from the caller stack, pushes them as arguments to `__udivsi3`, and receives the quotient in `d0`. It then multiplies the quotient by the divisor, using `__mulsi3` on classic m68k or `mulsl` on ColdFire, subtracts the product from the original dividend, and returns the difference as the remainder in `d0`.

## Dependencies
Dependencies are `<linux/export.h>`, `__udivsi3`, and either `__mulsi3` or ColdFire `mulsl`. The implementation also depends on the m68k calling convention for stack argument layout and result placement in `d0`.

## Integration Points
This helper is a compiler/runtime integration point rather than a hand-called subsystem API. Any compiled kernel code that needs unsigned modulo and cannot inline it may resolve to this symbol. Its correctness is directly tied to `__udivsi3` and the multiplication helper path.

## Risks
Because the remainder is reconstructed from quotient and product rather than computed directly, any error in quotient generation or multiplication yields silent arithmetic corruption. There is no explicit divide-by-zero guard. Stack offsets differ from `__udivsi3` because the routine pushes temporary arguments before re-reading caller values, so ABI drift would break it quickly.

## Test/Build Signals
Build signal: successful assembly and symbol export of `__umodsi3` together with link resolution of `__udivsi3` and `__mulsi3` where needed. Functional confidence comes from unsigned division/modulo operations in compiled kernel code and consistency between quotient/remainder pairs across architectures.
