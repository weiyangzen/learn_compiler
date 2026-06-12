# Research: sources/linux/arch/x86/math-emu/polynom_Xsig.S

## Purpose
Provides the core fixed-point Horner evaluator used by several transcendental approximation routines in `math-emu`.

## Important APIs/Data Structures
- Exports `polynomial_Xsig(Xsig *accum, unsigned long long x, unsigned long long terms[], int n)`.
- Works on `Xsig`, the emulator’s 12-byte fixed-point accumulator type.
- Uses stack-local slots for the running sum, current accumulator, and an overflow flag.

## Control Flow
- Starts from the highest-order coefficient, seeds the local sum, and iterates downward through the coefficient table.
- Each loop multiplies the current sum by the 64-bit input `x`, tracking whether the previous coefficient addition overflowed.
- Adds the next term into the local sum and remembers carry-out for the next multiplication step.
- After the Horner chain finishes, adds the 96-bit result into the caller-provided `accum`.

## Dependencies
- Includes `fpu_emu.h` for structure layout and ABI parameter macros.
- Called by the `poly_*` C files that build transcendental approximations on top of `Xsig`.

## Integration Points
- This is shared infrastructure rather than a user-visible instruction implementation.
- Its calling convention and overflow behavior are part of the implicit contract used by `poly_atan.c`, `poly_l2.c`, `poly_sin.c`, and `poly_tan.c`.

## Risks
- The header comment explicitly says intermediate overflow is mostly managed but final-result overflow is not; callers must choose coefficients and scaling carefully.
- It is 32-bit x86 assembly with hand-managed temporaries, so any ABI/layout drift in `Xsig` would silently break it.
- Overflow state intentionally feeds into the next iteration, which is subtle and easy to misread during maintenance.

## Test/Build Signals
- No standalone tests or runtime diagnostics.
- Build validation is mostly link-time and behavioral through higher-level transcendental instruction tests.
