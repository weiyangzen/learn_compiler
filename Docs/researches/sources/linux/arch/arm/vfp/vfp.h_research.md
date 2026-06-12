# Research: sources/linux/arch/arm/vfp/vfp.h

## Purpose
This header defines the core arithmetic helpers, data representations, classification logic, and low-level interfaces used by the ARM software VFP emulator. It is the mathematical substrate shared by single- and double-precision emulation code.

## Important APIs/data structures
- Bit-manipulation helpers:
  - `vfp_shiftright32jamming()`
  - `vfp_shiftright64jamming()`
  - `vfp_hi64to32jamming()`
  - `add128()`, `sub128()`, `mul64to128()`, `shift64left()`
  - `vfp_hi64multiply64()`
  - `vfp_estimate_div128to64()`
- Unpacked value structures:
  - `struct vfp_single`
  - `struct vfp_double`
- Register access interfaces:
  - `vfp_get_float()`, `vfp_put_float()`
  - `vfp_get_double()`, `vfp_put_double()`
- Pack/unpack and type classification:
  - `vfp_single_unpack()`, `vfp_single_pack()`, `vfp_single_type()`
  - `vfp_double_unpack()`, `vfp_double_pack()`, `vfp_double_type()`
- Normalization interfaces:
  - `vfp_single_normaliseround()`
  - `vfp_double_normaliseround()`
- Exception/type constants such as `VFP_NUMBER`, `VFP_ZERO`, `VFP_DENORMAL`, `VFP_INFINITY`, `VFP_NAN`, `VFP_EXCEPTION_ERROR`.

## Control flow
- The inline helpers implement sticky-bit right shifts, multiword arithmetic, and division/multiplication estimates needed by the software emulator.
- Packed IEEE-754 values are unpacked into normalized internal forms with explicit sign, exponent, and significand fields.
- Type classifiers distinguish numbers, zeros, denormals, infinities, and quiet/signalling NaNs.
- The header provides the conventions that `vfpsingle.c` and `vfpdouble.c` follow for operation dispatch, normalization, rounding, and exception propagation.

## Dependencies
- ARM integer division helper `do_div`.
- VFP register accessor implementations in `vfphw.S`.
- `asm/vfp.h` for architecture constants and FPSCR definitions.

## Integration points
- Included by `vfpsingle.c`, `vfpdouble.c`, and `vfpmodule.c`.
- Supplies the shared data model for software-emulated instructions reached from VFP exception handling.

## Risks
- This file encodes the emulator’s numeric invariants; mistakes here propagate broadly into rounding, denormal, NaN, and overflow behavior.
- The inline arithmetic depends on subtle carry and sticky-bit rules, so maintenance is high risk even though the code is mostly helper logic.

## Test/build signals
- Clean compilation in both C and assembly-adjacent contexts.
- Runtime confidence comes from correct floating-point emulation behavior across NaN, denormal, rounding-mode, and conversion edge cases.
