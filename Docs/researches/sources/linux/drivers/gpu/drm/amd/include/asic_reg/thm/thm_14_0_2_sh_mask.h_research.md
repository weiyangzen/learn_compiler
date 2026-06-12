# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/thm/thm_14_0_2_sh_mask.h

## Purpose

This header is the THM 14.0.2 shift/mask contract for the AMD GPU thermal-management address block `thm_thm_SmuThmDec`. It defines bit positions and masks for register fields used by ASIC-specific thermal, fan, pump, low-power, and sideband-management code.

The header complements `thm_14_0_2_offset.h`: the offset file identifies where the registers are, and this file identifies how individual fields are laid out inside the 32-bit register values.

## Important APIs/Data Structures

The public API is a set of `#define` constants named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Consumers use the `__SHIFT` value to align a field value and the `_MASK` value to clear, preserve, or extract that field.

Important macro groups include:

- `THM_TCON_CUR_TMP` for current-temperature slew/selection fields, including the 14.0.2-specific `REMOTE_TJ_SEL` field.
- `THM_TCON_HTC`, `THM_TCON_THERM_TRIP`, and `THM_CTF_DELAY` for HTC enable/status/logging, PROCHOT interrupt routing, therm-trip configuration, and CTF delay.
- `THM_GPIO_PROCHOT_CTRL`, `THM_GPIO_THERMTRIP_CTRL`, `THM_GPIO_PWM_CTRL`, `THM_GPIO_TACHIN_CTRL`, `THM_GPIO_PUMPOUT_CTRL`, and `THM_GPIO_PUMPIN_CTRL` for thermal/fan/pump GPIO pad behavior.
- `THM_THERMAL_INT_ENA`, `THM_THERMAL_INT_CTRL`, and `THM_THERMAL_INT_STATUS` for interrupt enables, thermal thresholds, and detection status.
- `THM_SW_TEMP`, `CG_MULT_THERMAL_*`, `CG_THERMAL_RANGE`, `CG_FDO_*`, `CG_TACH_*`, `CG_THERMAL_STATUS`, and `CG_PUMP_*` for software temperature, multi-thermal controls, range selection, fan duty/output control, tachometer, pump control, and status.
- `THM_TCON_LOCAL2` through `THM_TCON_LOCAL15` for Tj maximum values and associated sensor IDs. In 14.0.2 these are named around `TSEN1` and `TSEN2` rather than the larger TMON table present in the 13.0.2 mask header.
- `THM_BACO_CNTL`, `THM_BACO_TIMING0`, `THM_BACO_TIMING1`, `THM_BACO_TIMING2`, and `THM_BACO_TIMING` for BACO mode, isolation, reset, clock, exit, fence, and timing fields.
- `XTAL_CNTL` and `THM_PWRMGT` for crystal/reference clock and THM clock-gating controls.
- `SMUSBI_*`, `SBTSI_REMOTE_TEMP`, `SBRMI_*`, `SMBUS_*`, `SMUSBI_SMBUS`, `SMUSBI_ALERT`, and `SMBUS_BACO_*` for sideband, remote temperature, RMI command/data/status, SMBus electrical/timing/UDID fields, SMBus alert GPIO, and BACO SMBus address ranges.

The include guard `_thm_14_0_2_SH_MASK_HEADER` prevents duplicate macro definition.

## Control Flow

There is no executable control flow. The file is a preprocessor-only description of hardware bitfields. Runtime control flow appears in consumer code that reads or writes the corresponding registers.

The compile-time usage pattern is:

1. Include the 14.0.2 offset and shift/mask headers for the selected ASIC path.
2. Read a register or prepare a new 32-bit register value using the offset macro from `thm_14_0_2_offset.h`.
3. Use this header's mask and shift macros to extract, update, or test specific fields.
4. Write the result back or branch in consumer code based on decoded status bits.

## Dependencies

This file has no C include dependencies. It depends semantically on the THM 14.0.2 register address map and on consumers that use AMD's generated register macro naming convention.

It should stay aligned with `thm_14_0_2_offset.h`. For example, the offset header exposes `regTHM_BACO_CNTL`, and this mask header exposes `THM_BACO_CNTL__*` field definitions. The same relationship exists for the thermal controller, GPIO, fan, pump, SMUSBI, SBRMI, and SMBus register families.

## Integration Points

Thermal-control integration uses the `THM_TCON_*`, `THM_THERMAL_INT_*`, and `THM_SW_TEMP` fields for temperature reporting, thresholding, PROCHOT/HTC behavior, and interrupt handling.

Board-control integration uses the GPIO, fan, tachometer, and pump fields. The repeated GPIO layout lets code configure pad electrical settings and override output state for several thermal-related pins, while `CG_FDO_*`, `CG_TACH_*`, and `CG_PUMP_*` provide field definitions for fan and pump feedback loops.

Power-state integration uses the BACO and `THM_PWRMGT` fields. These masks define the bits that control isolation, clock selection, reset behavior, exit sequencing, fences, and clock gating.

Remote-management integration uses the SBTSI, SBRMI, SMUSBI, and SMBus fields. These macros define command bytes, read/write byte lanes, command status bits, SMBus timing margins, UDID fields, and alert-pin behavior.

## Risks

The biggest risk is cross-generation misuse. The file intentionally differs from the 13.0.2 mask header: 14.0.2 adds `THM_TCON_CUR_TMP__REMOTE_TJ_SEL`, omits the large 13.0.2 TMON0/TMON1 RDIL/RDIR tables, includes BACO and SMUSBI/SMBus pad/range definitions, and removes some reserved therm-trip field definitions. Code that assumes the older field set may fail to compile or, worse, target the wrong bit if names are manually substituted.

Another risk is treating masks as typed APIs. They are raw constants, so the compiler cannot prevent applying an `SMBUS_*` mask to a `THM_TCON_*` value or pairing this header with offsets from another ASIC generation.

Several fields affect safety-critical thermal behavior or low-power sequencing, including therm-trip, PROCHOT, BACO, and clock gating. Incorrect writes can change hardware protection behavior, fan/pump control, or sideband readiness.

## Test/Build Signals

There are no direct unit tests or runtime checks in the header. The main build signal is successful compilation of THM 14.0.2 consumer code that includes both this file and the corresponding offset header.

Useful static validation includes verifying that the include guard is unique, every field has matching shift and mask constants, masks fit in 32 bits, register-field group names align with `thm_14_0_2_offset.h`, and intentional 14.0.2 differences from 13.0.2 are preserved.

