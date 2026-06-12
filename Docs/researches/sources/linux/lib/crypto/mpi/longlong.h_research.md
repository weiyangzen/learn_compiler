# Research: sources/linux/lib/crypto/mpi/longlong.h

## Purpose
`longlong.h` supplies the low-level double-limb arithmetic macros used by the MPI limb helpers: add/subtract two-limb values, multiply one limb into a two-limb product, divide a two-limb numerator by one limb, and count normalization shifts.

## Important APIs/Data Structures
- `add_ssaaaa()` and `sub_ddmmss()` implement two-limb addition/subtraction with carry/borrow.
- `umul_ppmm()` and `smul_ppmm()` produce high and low product limbs.
- `udiv_qrnnd()` and `sdiv_qrnnd()` divide a double-limb value and return quotient/remainder.
- `UDIV_NEEDS_NORMALIZATION`, `UMUL_TIME`, and `UDIV_TIME` guide division algorithms in `mpih-div.c`.
- Helper typedefs such as `UWtype`, `UHWtype`, `UDWtype`, and `W_TYPE_SIZE` must be provided before inclusion.

## Control Flow
The header selects architecture-specific inline assembly when available, grouped by CPU family. If no implementation is selected, generic C fallbacks split limbs into half-limbs for multiplication and use `__udiv_qrnnd_c()` for normalized division.

## Dependencies
- Requires `linux/count_zeros.h`.
- Depends on MPI type definitions from `mpi-internal.h`, which defines the limb word types and `W_TYPE_SIZE`.
- Many branches depend on compiler/architecture preprocessor symbols.

## Integration Points
`mpih-div.c`, `mpih-mul.c`, `mpi-pow.c`, and `mpi-div.c` include this header for arithmetic primitives. The timing macros are used to decide whether pre-inverted division is worthwhile.

## Risks
Architecture-specific inline assembly is sensitive to compiler constraints, endian behavior, and kernel restrictions on special registers. Division callers rely on documented preconditions such as normalized divisors for some paths.

## Test/Build Signals
Build coverage comes from compiling MPI on target architectures. Functional signals are successful big-number multiplication, division, modular reduction, and exponentiation tests across limb sizes.
