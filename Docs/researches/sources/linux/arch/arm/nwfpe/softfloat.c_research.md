# Research: sources/linux/arch/arm/nwfpe/softfloat.c

## Purpose
This file is the implementation body of the NWFPE software floating-point engine for ARM. It provides integer conversions, rounding, comparisons, and arithmetic for IEEE single precision (`float32`), double precision (`float64`), and optionally extended precision (`floatx80`) when `CONFIG_FPE_NWFPE_XP` enables it through the header.

## Important APIs/data structures
- Public arithmetic and conversion entry points are the exported function families such as `int32_to_float32`, `float32_to_int32`, `float32_add/sub/mul/div/rem/sqrt`, `float64_*`, and `floatx80_*`.
- The central state carrier is `struct roundingData *roundData`, passed to most operations so the code can read the rounding mode and accumulate exception flags.
- Internal helpers split into three recurring groups:
  - field extraction and packing helpers such as `extractFloat32Frac`, `extractFloat64Exp`, and `packFloatx80`
  - normalization and rounding helpers such as `normalizeFloat32Subnormal`, `roundAndPackFloat64`, and `normalizeRoundAndPackFloatx80`
  - magnitude helpers such as `addFloat32Sigs` and `subFloat64Sigs` that implement sign-agnostic arithmetic kernels
- The file depends on primitive multiword operations and target-special behavior through `softfloat-macros` and `softfloat-specialize`.

## Control flow
- Most public entry points follow the same pipeline:
  1. Decode sign, exponent, and fraction fields.
  2. Handle special encodings first: zero, subnormal, infinity, and NaN.
  3. Normalize denormals when needed.
  4. Perform the core arithmetic in widened integer form.
  5. Call the relevant `roundAndPack*` helper to apply rounding mode, detect overflow/underflow, and set `roundData->exception`.
- Addition and subtraction first compare operand signs, then dispatch into `addFloat*Sigs` or `subFloat*Sigs`, which align significands before combining them.
- Multiplication and division expand significands, compute the raw product or quotient, then normalize and round.
- Remainder and square root have longer iterative paths and more special-case exits than add/mul/div.
- Extended precision repeats the same control structure with wider intermediates and two-word significand handling.

## Dependencies
- Includes `asm/div64.h` for 64-bit division support on ARM.
- Includes `fpa11.h` for scalar types like `bits32`, `bits64`, `flag`, `int8`, and `struct roundingData`.
- Includes `softfloat-macros` for low-level operations such as count-leading-zeros, right-shift jamming, and multiword arithmetic.
- Includes `softfloat-specialize` for target policy such as tininess detection and NaN behavior.
- Uses rounding and exception constants declared in `softfloat.h`.

## Integration points
- This file is the executable backend for the function prototypes declared in `softfloat.h`.
- It is written to be called by the ARM NWFPE emulator layer via `struct roundingData`, not by hardware FP instructions.
- Policy is intentionally split: generic arithmetic stays here while target-specific behaviors are injected through the specialized include files.
- Optional `floatx80` support integrates through the `FLOATX80` conditional shared with the header.

## Risks
- The file is large and heavily table-less, so behavioral correctness depends on many hand-coded special cases and normalization paths.
- Exception handling is side-effect based through `roundData->exception`; callers must initialize and consume that structure correctly.
- Extended precision paths and integer conversion overflow cases are especially easy to regress because they combine multiword arithmetic with nuanced IEEE rules.
- Underflow behavior depends on `float_detect_tininess`, so incorrect policy initialization changes visible semantics without changing call sites.
- The source contains historical SoftFloat code with target adaptation layers; subtle mismatches between helper macros and this implementation would surface as silent arithmetic errors.

## Test/build signals
- Build-time feature gating is indirect: extended precision code is compiled only when `FLOATX80` is defined through the header.
- The large number of standalone public entry points suggests good unit-test granularity, especially around conversions, NaNs, infinities, denormals, and rounding modes.
- Internal structure shows natural regression targets:
  - same-sign vs opposite-sign add/sub
  - subnormal normalization paths
  - `roundAndPack*` overflow/underflow boundaries
  - `*_round_to_int` behavior across all rounding modes
- The code is intended for kernel use, so build confidence mainly comes from successful NWFPE compilation and focused arithmetic conformance tests rather than ordinary userspace execution.
