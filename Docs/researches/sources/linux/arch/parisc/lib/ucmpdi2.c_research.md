# Research: sources/linux/arch/parisc/lib/ucmpdi2.c

## Purpose
- Supplies the libgcc-style unsigned 64-bit comparison helper `__ucmpdi2` for PA-RISC builds that need software support routines.
- Encodes the result in the libgcc convention used by compiler-generated helper calls.

## Important APIs/Data Structures
- `union ull_union` overlays an `unsigned long long` with `high` and `low` 32-bit words.
- `word_type __ucmpdi2(unsigned long long a, unsigned long long b)` returns `0` if `a < b`, `1` if equal, and `2` if `a > b`.
- `word_type` comes from `<linux/libgcc.h>` and matches the compiler runtime ABI.

## Control Flow
- The function splits both operands into `high` and `low` words through `ull_union`.
- It compares the high words first and returns immediately on inequality.
- If the high words match, it compares the low words and returns the same three-way encoded result.

## Dependencies
- Includes `<linux/module.h>` and `<linux/libgcc.h>`.
- Assumes a 32-bit word decomposition layout for the helper’s union fields, matching the kernel’s libgcc support expectations.

## Integration Points
- Provides a compiler runtime helper that may be emitted by generated code for unsigned 64-bit comparisons on targets lacking direct support.
- Lives in the PA-RISC architecture library alongside other low-level compiler and memory primitives.

## Risks
- The return encoding is non-obvious; callers must obey the libgcc ABI rather than expecting a normal negative/zero/positive integer compare result.
- Portability relies on the expected word ordering in `ull_union`; changing the ABI assumptions would break comparisons.

## Test/Build Signals
- Build signal is successful resolution of compiler references to `__ucmpdi2`.
- Runtime validation is indirect: any generated code using unsigned 64-bit comparisons must branch correctly.
- Failures would surface as subtle miscompares in arithmetic-heavy code rather than an obvious local test failure.
