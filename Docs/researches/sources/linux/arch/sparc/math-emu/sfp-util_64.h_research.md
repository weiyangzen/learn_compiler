# Research: sources/linux/arch/sparc/math-emu/sfp-util_64.h

## Purpose
Defines the SPARC64 machine layer used by soft-fp, supplying word arithmetic, multiply, and divide helpers tuned for 64-bit register width and SPARC V9 instructions.

## Important APIs/Data Structures
- Macros: `add_ssaaaa`, `sub_ddmmss`, `umul_ppmm`, `udiv_qrnnd`, `UDIV_NEEDS_NORMALIZATION`, `abort`.
- Uses 64-bit soft-fp word types such as `UDItype`, `UWtype`, and `USItype`.
- `umul_ppmm` is implemented as a C/asm hybrid that combines several `mulx` partial products.

## Control Flow
- Header macros inline directly into soft-fp arithmetic expansions.
- `udiv_qrnnd` uses a pure-C multiword algorithm rather than the SPARC32 assembly loop, reflecting different performance/correctness tradeoffs on sparc64.
- `add_ssaaaa` and `sub_ddmmss` use carry-sensitive inline assembly for high/low word pair arithmetic.

## Dependencies
- Includes kernel type and byte-order headers.
- Requires soft-fp type definitions and conventions from the headers included by `math_64.c`.

## Integration Points
- Included by `math_64.c` as the architecture-specific substrate beneath `soft-fp.h`, `single.h`, `double.h`, and `quad.h`.
- Shapes how emulated quad and conversion operations perform wide integer arithmetic internally.

## Risks
- Mixed inline asm and C arithmetic make maintenance subtle; changing constraints or temporary usage could affect code generation.
- `UDIV_NEEDS_NORMALIZATION` is set to `1`, so upstream soft-fp paths may assume normalized divisors and will misbehave if this contract changes unintentionally.

## Test/Build Signals
- The practical validation signal is successful `math_64.c` emulation behavior across conversions and quad arithmetic.
- Because this header is macro-only, most failures surface as wrong emulation results rather than obvious link errors.
