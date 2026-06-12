# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/thm/thm_9_0_sh_mask.h

## Purpose

`thm_9_0_sh_mask.h` is a generated AMDGPU thermal-management register field header for the THM 9.0 block. It defines named bit shifts and masks for temperature sensing, thermal controller, fan and pump control, GPIO pads, BACO/MACO power behavior, SBRMI/SBTSI, SMBus, and remote thermal monitor registers.

The file contains no executable logic. Its purpose is to let AMDGPU code manipulate THM register fields by symbolic names instead of embedding raw bit positions and masks in driver code.

## Important APIs/Data Structures

The public API is the header guard `_thm_9_0_SH_MASK_HEADER` and the generated macro set shaped as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

Important register families include:

- Thermal controller fields for `THM_TCON_CUR_TMP`, `THM_TCON_HTC`, `THM_TCON_THERM_TRIP`, and `THM_TCON_LOCAL0` through `THM_TCON_LOCAL13`.
- GPIO pad-control fields for PROCHOT, THERMTRIP, PWM, tachometer input, pump output/input, and MACO enable control pads.
- Interrupt fields for `THM_THERMAL_INT_ENA`, `THM_THERMAL_INT_CTRL`, and `THM_THERMAL_INT_STATUS`.
- Thermal monitor data fields for `THM_TMON0_*`, `THM_TMON1_*`, and remote start/end registers for TMON0 through TMON3.
- Temperature and coefficient fields for die temperature registers, thermal monitor coefficients, and remote temperature reporting.
- Fan control fields for `CG_FDO_CTRL0`, `CG_FDO_CTRL1`, `CG_FDO_CTRL2`, `CG_TACH_CTRL`, `CG_TACH_STATUS`, and `CG_THERMAL_STATUS`.
- Pump control fields for `CG_PUMP_CTRL0`, `CG_PUMP_CTRL1`, `CG_PUMP_CTRL2`, `CG_PUMP_TACH_CTRL`, `CG_PUMP_TACH_STATUS`, and `CG_PUMP_STATUS`.
- Power-state fields for `THM_BACO_CNTL`, `THM_BACO_TIMING0`, `THM_BACO_TIMING1`, `THM_BACO_TIMING2`, and `THM_BACO_TIMING`.
- Sideband-management fields for `SBTSI_REMOTE_TEMP`, `SBRMI_CONTROL`, command/data/status registers, APIC/MCE status registers, and SMBus command, timing, trigger, UDID, BACO dummy, and address range registers.

## Control Flow

There is no runtime control flow in the header. The effective flow is compile-time register field selection:

1. ASIC-specific AMDGPU code includes the THM 9.0 offset/default headers and this shift/mask header.
2. Runtime code reads or writes a THM register through AMDGPU register access helpers.
3. Consumers use the `..._MASK` and `...__SHIFT` macros to extract, test, clear, or compose individual fields.
4. Hardware sequencing, polling, interrupt acknowledgement, and read-modify-write ordering are implemented by the caller, not by this header.

The macro order follows the generated hardware register map and is useful for traceability, but it is not an execution sequence.

## Dependencies

This file has no `#include` directives and defines no types or functions. It depends on AMDGPU generated-register conventions and must be paired with the matching THM 9.0 offset definitions so the field layouts are applied to the intended registers.

The numeric masks assume the THM 9.0 hardware layout. Consumers depend on external AMDGPU register I/O helpers, ASIC discovery/selection code, interrupt handling, and power-management code to choose and access the correct register block.

## Integration Points

Thermal and power-management code uses these fields to read current temperatures, configure HTC/PROCHOT/thermal-trip behavior, set thermal interrupt thresholds, and interpret thermal status. Fan and pump code uses the `CG_FDO_*`, tachometer, and pump fields to drive cooling devices and read feedback status.

The GPIO fields integrate with pad muxing and external thermal signal wiring. BACO/MACO fields integrate with low-power entry/exit behavior. SBRMI, SBTSI, and SMBus fields integrate with platform sideband management, remote temperature access, and BACO address routing.

## Risks

Using these field macros with a non-THM-9.0 offset header can compile cleanly while targeting the wrong bits. Many fields control thermal protection, PROCHOT, THERMTRIP, fan, pump, and power-state behavior, so incorrect masks or unguarded writes can cause thermal events to be missed, asserted incorrectly, or left uncleared.

Several fields are status, log, interrupt, command, or trigger bits with side effects. Callers must use the access rules from the hardware sequence rather than assuming every field is safe for a generic read-modify-write. Reserved fields and wide data fields also require preservation unless documentation says otherwise.

The file is generated-style data. Manual edits risk desynchronizing it from the companion THM offset/default headers and from upstream AMD register specifications.

## Test/Build Signals

Build signal is successful compilation of AMDGPU configurations that select THM 9.0 and reference these field macros. Header hygiene signal is duplicate inclusion without redefinition problems due to `_thm_9_0_SH_MASK_HEADER`.

Runtime validation requires matching hardware or register-level simulation: temperature reads should decode correctly, thermal interrupts should arm and acknowledge as expected, fan and pump duty/tachometer paths should behave correctly, and BACO/MACO/SBRMI/SMBus paths should not regress suspend, low-power, or sideband-management behavior.
