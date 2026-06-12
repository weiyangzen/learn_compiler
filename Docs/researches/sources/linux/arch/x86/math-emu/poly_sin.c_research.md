# Research: sources/linux/arch/x86/math-emu/poly_sin.c

## Purpose
Implements polynomial approximations for sine and cosine on already range-reduced arguments, using separate approximation domains to keep error bounded.

## Important APIs/Data Structures
- Exports `poly_sine(FPU_REG *st0_ptr)` and `poly_cos(FPU_REG *st0_ptr)`.
- Uses several coefficient tables for lower and upper subranges: `pos_terms_l`, `neg_terms_l`, `pos_terms_h`, and `neg_terms_h`.
- Uses `Xsig` intermediates and the fixed-point helpers from `poly.h`.

## Control Flow
- `poly_sine()` splits work into two ranges. For small arguments it evaluates a direct sine series on `x^2`/`x^4`. For larger reduced arguments it converts `sin(x)` into `cos(pi/2-x)` and evaluates a cosine-like series instead.
- Both paths use fixed-point polynomial evaluation, then apply a correction for the truncated `pi/2` constant with a hand-tuned `fix_up`.
- `poly_cos()` uses a similar two-range split, but the low-range path is direct cosine and the high-range path converts through `pi/2-x` and then reuses the sine-like series structure.
- Both routines round to an `FPU_REG` result and copy back to `st(0)`.

## Dependencies
- Includes `exception.h`, `reg_constant.h`, `fpu_emu.h`, `fpu_system.h`, `control_w.h`, and `poly.h`.
- Depends on `polynomial_Xsig()`, `mul64_Xsig()`, `mul_Xsig_Xsig()`, `shr_Xsig()`, `round_Xsig()`, `FPU_copy_to_reg0()`, and internal multiply helpers like `mul_32_32()`.

## Integration Points
- These functions expect input that has already been reduced into a limited range near `[0, pi/2]`.
- They write directly to x87 register stack slot 0 and rely on the caller for broader argument reduction and sign policy.

## Risks
- Accuracy depends on multiple hand-chosen boundaries and `pi/2` correction terms; mistakes here are most visible near transition points.
- The larger-argument paths are sensitive to cancellation because they subtract the reduced argument from an approximate `pi/2`.
- The routines assume the caller has provided a valid reduced-domain operand; `PARANOID` checks catch some violations but not all in production.

## Test/Build Signals
- No standalone tests in the file.
- Built and exercised through the x87 emulator’s transcendental instruction paths, with extra debug checking available under `PARANOID`.
