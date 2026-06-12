# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/thm/thm_9_0_default.h

## Purpose

`thm_9_0_default.h` records reset/default 32-bit values for THM 9.0 registers in the `thm_thm_SmuThmDec` address block. It is a generated hardware metadata header used by driver code, tests, or register-dump tooling to know the expected default state of THM 9.0 thermal, GPIO, TMON, fan, pump, BACO, sideband, and SMBus registers.

Unlike an offset header, this file does not say where registers live. It supplies `mm<REGISTER>_DEFAULT` constants that pair naturally with THM 9.0 offset and shift/mask headers.

## Important APIs/Data Structures

The file exports macro constants under `_thm_9_0_DEFAULT_HEADER`.

- Core THM defaults include `mmTHM_TCON_CUR_TMP_DEFAULT`, `mmTHM_TCON_HTC_DEFAULT`, and `mmTHM_TCON_THERM_TRIP_DEFAULT`.
- GPIO-related defaults cover PROCHOT, THERMTRIP, PWM, tachometer input, pump output/input, and MACO enable control.
- Interrupt defaults cover `mmTHM_THERMAL_INT_ENA_DEFAULT`, `mmTHM_THERMAL_INT_CTRL_DEFAULT`, and `mmTHM_THERMAL_INT_STATUS_DEFAULT`.
- TMON defaults include `mmTHM_TMON0_RDIL*_DATA_DEFAULT`, `mmTHM_TMON0_RDIR*_DATA_DEFAULT`, equivalent TMON1 data registers, interrupt/debug registers, coefficients, and remote start/end ranges for TMON0 through TMON3.
- Temperature and control defaults include per-die temperature, `mmCG_MULT_THERMAL_CTRL_DEFAULT`, `mmCG_MULT_THERMAL_STATUS_DEFAULT`, and `mmCG_THERMAL_STATUS_DEFAULT`.
- Fan and pump defaults cover `mmCG_FDO_CTRL*`, tach control/status, `mmCG_PUMP_CTRL*`, pump tach control/status, and pump status.
- BACO and crystal defaults include `mmTHM_BACO_CNTL_DEFAULT`, `mmTHM_BACO_TIMING*`, `mmTHM_BACO_TIMING_DEFAULT`, and `mmXTAL_CNTL_DEFAULT`.
- Sideband and SMBus defaults include SBTSI remote temperature, SBRMI command/data/status registers, SMBus control/timing/trigger/UDID registers, and SMBus BACO address ranges.

The macros preserve raw hex reset values and do not expose field-level interpretation directly.

## Control Flow

There is no runtime control flow. The compile-time usage pattern is:

1. Include the header for THM 9.0 default values.
2. Use a default macro as a comparison baseline, initialization value, or generated table element.
3. Combine it with offsets from `thm_9_0_offset.h` and bitfields from a matching shift/mask header when interpreting individual fields.

The file is a flat list of definitions ordered by the generated register map.

## Dependencies

This header has no direct includes and no link-time dependencies. It depends on the generated THM 9.0 register database and on consumers selecting THM 9.0-specific offsets and masks.

Expected companion artifacts include:

- `thm_9_0_offset.h` for the register offsets corresponding to these default values.
- A THM 9.0 shift/mask header for field-level interpretation.
- AMDGPU ASIC initialization, diagnostics, or register validation code that uses default-value macros.

## Integration Points

The file integrates with code that needs expected reset state for THM 9.0 hardware. This can include hardware bring-up, debug dumps, golden-register validation, register initialization sequences, or documentation generation.

The nonzero defaults are integration signals:

- `mmTHM_TCON_HTC_DEFAULT` and `mmTHM_TCON_THERM_TRIP_DEFAULT` define initial thermal-controller/trip behavior.
- GPIO defaults such as `0x000000f9` and `0x001000f9` describe initial pad control state.
- Fan/pump control defaults provide predefined duty/tach control values.
- BACO timing defaults define power-state transition timing values.
- SMBus timing/control defaults provide initial management-bus behavior.

## Risks

- Default values can be treated as normative by tests or initialization code. If the generated value is stale for a stepping or ASIC variant, validation may fail or driver code may program inappropriate settings.
- The file does not identify volatile registers. Many status-like registers default to zero but may not read back as zero after hardware starts.
- Defaults are raw 32-bit values, so field-level meaning requires the matching shift/mask header. Reading meaning from the hex values alone is error-prone.
- Some defaults apply to thermal safety, fan/pump control, BACO timing, and SMBus behavior. Incorrect use as write values can alter power or thermal behavior.
- The macro prefix is `mm`, matching THM 9.0 conventions. Consumers that expect newer `reg`-prefixed names must not mix this header with THM 15.0.0 code.

## Test/Build Signals

Compile-time signals are limited to successful inclusion and macro resolution.

Useful validation includes:

- Generated-register diff checks against the authoritative THM 9.0 source database.
- Register reset tests comparing hardware readbacks against these defaults where the register is stable and safe to read.
- Driver initialization tests that confirm writing or comparing defaults does not regress fan, pump, thermal interrupt, BACO, sideband, or SMBus behavior.
- Static checks that every default macro has a corresponding offset macro in `thm_9_0_offset.h`, except where generated metadata intentionally omits an addressable register.
