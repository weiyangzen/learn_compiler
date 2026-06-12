# Research: sources/linux/arch/sparc/math-emu/sfp-util_32.h

## Purpose
Provides SPARC32-specific machine primitives required by the shared soft-fp framework, including doubleword add/subtract, partial multiply, and quotient/remainder helpers used by floating-point emulation internals.

## Important APIs/Data Structures
- Macros: `add_ssaaaa`, `sub_ddmmss`, `umul_ppmm`, `udiv_qrnnd`, `UDIV_NEEDS_NORMALIZATION`, `abort`.
- Defines `__BYTE_ORDER` from the active endianness configuration.
- Uses SPARC inline assembly with `%y`, `mulscc`, carry flags, and explicit register constraints.

## Control Flow
- No runtime function bodies exist; consumers expand macros inline inside soft-fp arithmetic code.
- `umul_ppmm` emits a fixed multiply-step instruction sequence.
- `udiv_qrnnd` emits an inlined long-division loop that shifts numerator bits while building quotient and remainder.

## Dependencies
- Includes kernel type and byte-order headers.
- Depends on type aliases supplied by soft-fp headers such as `USItype`.

## Integration Points
- Included by `math_32.c` before `soft-fp.h` support headers are used.
- Supplies the machine-dependent layer the soft-fp package expects for SPARC32 word operations.

## Risks
- Macro expansions are large and side-effect-sensitive; argument expressions must already obey soft-fp calling conventions.
- `abort()` is redefined to `return 0`, so error propagation is intentionally shaped for kernel trap handlers rather than generic library semantics.

## Test/Build Signals
- Successful compilation of `math_32.c` is the primary build signal.
- Arithmetic correctness is indirectly validated through floating-point emulation results rather than standalone unit calls to this header.
