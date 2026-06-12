# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/thm/thm_11_0_2_sh_mask.h

## Purpose
This generated AMDGPU header defines bit shifts and masks for the THM 11.0.2 thermal-management register subset. It complements `thm_11_0_2_offset.h` by describing the field layout inside the temperature-status, fan-control, tachometer, interrupt, thermal-trip, and thermal-status registers.

## Important APIs/Data Structures
- Header guard: `_thm_11_0_2_SH_MASK_HEADER`.
- Field macro pattern: `<REGISTER>__<FIELD>__SHIFT` gives the starting bit, and `<REGISTER>__<FIELD>_MASK` gives the positioned mask.
- `CG_MULT_THERMAL_STATUS` exposes `ASIC_MAX_TEMP` and `CTF_TEMP`.
- Fan-control fields include `CG_FDO_CTRL0__FDO_STATIC_DUTY`, `CG_FDO_CTRL1__FMAX_DUTY100`, and `CG_FDO_CTRL2__TMIN` plus `CG_FDO_CTRL2__FDO_PWM_MODE`.
- Tachometer control exposes `CG_TACH_CTRL__TARGET_PERIOD`.
- Thermal interrupt fields include set/clear enables in `THM_THERMAL_INT_ENA` and threshold/mask/hardware-IH-credit fields in `THM_THERMAL_INT_CTRL`.
- Thermal-trip fields in `THM_TCON_THERM_TRIP` cover pad polarity, trip state, threshold-exceeded state, enable, trip limit, reserved ranges, and software-triggered thermal trip.
- `CG_THERMAL_STATUS__FDO_PWM_DUTY` exposes the observed fan PWM duty field.

## Control Flow
There is no runtime control flow in this file. Consumer code reads or writes registers identified by `thm_11_0_2_offset.h`, applies these masks to clear or select a field, shifts values according to the corresponding `__SHIFT` macro, and then interprets or writes the resulting 32-bit value.

## Dependencies
- Depends only on the C preprocessor.
- Semantically paired with `thm_11_0_2_offset.h`; this header has field positions but no register addresses.
- Field constants assume 32-bit register words and AMDGPU's generated register naming conventions.
- Correctness depends on the THM 11.0.2 hardware register specification.

## Integration Points
- Temperature telemetry paths use `CG_MULT_THERMAL_STATUS__ASIC_MAX_TEMP` and `CG_MULT_THERMAL_STATUS__CTF_TEMP` to decode aggregate thermal values.
- Fan-management paths use the `CG_FDO_*`, `CG_TACH_CTRL__TARGET_PERIOD`, and `CG_THERMAL_STATUS__FDO_PWM_DUTY` fields to program PWM behavior and read current duty.
- Interrupt setup uses `THM_THERMAL_INT_ENA` and `THM_THERMAL_INT_CTRL` to enable high/low/trigger interrupt sources, set digital thresholds, mask sources, and enable hardware interrupt handling.
- Thermal-protection setup uses `THM_TCON_THERM_TRIP` fields for trip threshold, enable, status sensing, pad polarity, and software trip.
- Register-access helpers typically combine these field definitions with `REG_SET_FIELD`, `REG_GET_FIELD`, bitwise masking, or equivalent local AMDGPU macros.

## Risks
- A wrong field mask can corrupt adjacent control bits, especially in `THM_THERMAL_INT_CTRL` where threshold and multiple masks share one word.
- Reserved fields are exposed as masks but should not be used as feature controls.
- The header does not specify temperature scaling or signedness; callers must apply the correct unit conversion for `ASIC_MAX_TEMP`, `CTF_TEMP`, threshold, and trip-limit fields.
- Fan/PWM field widths are small and can truncate out-of-range values if callers do not validate inputs before shifting.
- Mixing this 11.0.2 field map with another generation's offsets can compile while producing wrong register behavior.

## Test/Build Signals
- Compile-time signals include missing macro errors from consumers and preprocessor conflicts if incompatible generated headers are included together.
- Runtime signals include correct sensor readings, stable fan duty reporting, successful PWM/tachometer programming, and expected thermal interrupt/trip behavior on THM 11.0.2 hardware.
- Thermal stress or fan-control tests can reveal bitfield mistakes through thresholds firing at the wrong temperatures or PWM duty not matching requested values.
