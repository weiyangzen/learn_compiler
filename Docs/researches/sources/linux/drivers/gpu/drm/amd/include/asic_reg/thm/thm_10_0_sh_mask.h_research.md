# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/thm/thm_10_0_sh_mask.h

## Purpose
This generated AMDGPU register header defines bit shifts and masks for the THM 10.0 thermal-management register block. It does not provide executable code; it gives C preprocessor constants that let driver code extract, compose, or update fields in THM, CG fan/tachometer, temperature-monitor, SMBus, SBTSI, and SBRMI registers without hard-coding bit positions.

## Important APIs/Data Structures
- Header guard: `_thm_10_0_SH_MASK_HEADER`.
- Register field macro pattern: `<REGISTER>__<FIELD>__SHIFT` gives the starting bit, and `<REGISTER>__<FIELD>_MASK` gives the already-positioned mask.
- Core thermal control/status fields include `THM_TCON_CUR_TMP`, `THM_TCON_HTC`, `THM_TCON_THERM_TRIP`, `THM_CTF_DELAY`, `THM_THERMAL_INT_ENA`, `THM_THERMAL_INT_CTRL`, and `THM_THERMAL_INT_STATUS`.
- Temperature-monitor data fields repeat across `THM_TMON0_RDIL0_DATA` through `THM_TMON0_RDIL15_DATA`, `THM_TMON0_RDIR0_DATA` through `THM_TMON0_RDIR15_DATA`, and `THM_TMON0_INT_DATA`, each exposing `Z`, `VALID`, and `TEMP` fields.
- TMON control/configuration fields include `THM_TMON0_CTRL`, `THM_TMON0_CTRL2`, `THM_TMON0_DEBUG`, `THM_TMON_CONFIG`, `THM_TMON_CONFIG2`, `THM_TMON0_COEFF`, and local aggregator registers `THM_TCON_LOCAL0` through `THM_TCON_LOCAL13`.
- Fan, pump, and aggregate thermal fields include `CG_MULT_THERMAL_CTRL`, `CG_MULT_THERMAL_STATUS`, `CG_THERMAL_RANGE`, `CG_FDO_CTRL0`, `CG_FDO_CTRL1`, `CG_FDO_CTRL2`, `CG_TACH_CTRL`, `CG_TACH_STATUS`, `CG_THERMAL_STATUS`, `CG_PUMP_CTRL*`, `CG_PUMP_TACH_*`, and `CG_PUMP_STATUS`.
- Sideband-management fields cover `THM_PWRMGT`, `SMUSBI_*`, `SBTSI_REMOTE_TEMP`, `SBRMI_*`, `SMBUS_*`, `THM_TMON0_REMOTE_*`, `THM_TMON1_REMOTE_*`, `THM_TMON2_REMOTE_*`, and `THM_TMON3_REMOTE_*`.

## Control Flow
There is no runtime control flow in this file. The C preprocessor substitutes these constants into code that reads a register, masks a field, shifts it into logical position, modifies it, then writes the register back through the AMDGPU register-access layer. The practical flow is driven by consumer code: include the matching THM offset header, read or write a THM register address, and use this file's masks and shifts to isolate individual hardware fields.

## Dependencies
- Depends only on the C preprocessor and inclusion into C/C++ compilation units.
- Intended to be paired with a matching THM 10.0 offset-address header from the same generated register family.
- Field values assume 32-bit register words; masks use hexadecimal constants with an `L` suffix.
- The file is generated from AMD ASIC register descriptions, so correctness depends on the hardware specification rather than local algorithmic logic.

## Integration Points
- AMDGPU thermal and power-management code can use the `THM_TCON_*` and `THM_THERMAL_INT_*` macros to configure thermal trips, PROCHOT/HTC behavior, interrupt thresholds, and interrupt status handling.
- Sensor-reading paths can use the `THM_TMON*`, `THM_DIE*_TEMP`, `THM_SW_TEMP`, `CG_MULT_THERMAL_STATUS`, and `CG_THERMAL_STATUS` fields to decode validity and temperature values from raw register reads.
- Fan and pump control paths can use `CG_FDO_*`, `CG_TACH_*`, and `CG_PUMP_*` fields for PWM duty, tachometer periods, target periods, status, and pump-related control.
- Platform sideband paths can use `SMBUS_*`, `SMUSBI_*`, `SBTSI_*`, and `SBRMI_*` fields to configure or inspect remote thermal-management communication windows.
- The macros are ABI-like within the driver source: renamed or changed macros break any C code that references the register-field names.

## Risks
- A mask/shift mismatch can silently program the wrong hardware bits, producing incorrect temperature readings, broken interrupt behavior, or unsafe fan/pump control.
- The repeated RDIL/RDIR sensor macros are structurally similar; copy/paste mistakes in consumers can read a valid field from the wrong remote/local diode index.
- Reserved fields such as `RSVD2`, `RSVD3`, and spare sideband bits should not be treated as stable software interfaces even though masks are present.
- The header has no type checking. Applying a `THM_10_0` field macro to a different ASIC generation or an unrelated register can compile but corrupt the intended hardware access.
- Values with sign, scaling, or hardware-unit semantics are not documented here; callers must know each register's encoding before converting raw bitfields to temperatures, times, or duty cycles.

## Test/Build Signals
- Compile-time signals include missing macro errors, duplicate macro warnings if included with incompatible generated headers, and syntax/preprocessor failures.
- Runtime validation comes from GPU thermal telemetry, fan/pump behavior, PROCHOT/thermal-trip handling, interrupt delivery, and stability under thermal stress.
- Register read/write tracing or debugfs/sysfs sensor outputs can reveal wrong masks through implausible temperatures, stuck validity bits, or impossible PWM/tachometer values.
- Since this file is constants-only, unit tests are unlikely to target it directly; meaningful coverage comes from building AMDGPU consumers and exercising thermal-management paths on matching hardware.
