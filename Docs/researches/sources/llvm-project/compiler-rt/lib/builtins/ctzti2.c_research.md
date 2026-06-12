# Research: sources/llvm-project/compiler-rt/lib/builtins/ctzti2.c

## Purpose
Implements `__ctzti2`, the count-trailing-zeroes compiler builtin for 128-bit integers.

## Important APIs/Data Structures
Exports `__ctzti2` with `COMPILER_RT_ABI`. It uses `ti_int`/`tu_int`-family typedefs and word-union helpers from `int_lib.h` to reason about fixed-width halves.

## Control Flow
The function tests the low word first, returns the low-word trailing-zero count when nonzero, and otherwise adds the low-word width to the trailing-zero count of the high word. A zero input returns the full type width.

## Dependencies
Depends on `int_lib.h` and, for wider variants, on sibling compiler-rt helpers such as `__clzsi2`, `__ctzsi2`, or `__ffsdi2` by direct call or equivalent inlined logic.

## Integration Points
Used when frontend or optimizer emits `__ctzti2` for targets without a native instruction or when ABI-compatible libgcc symbols are required.

## Risks
The boundary between low and high words is the primary risk. The code must not accidentally call a builtin that the compiler lowers back to this same symbol.

## Test/Build Signals
Build signal is a single exported `__ctzti2` symbol with no libc requirement. Tests should include zero, one, highest-bit-only, lowest-bit-only, and cross-half boundary values for 128-bit inputs.
