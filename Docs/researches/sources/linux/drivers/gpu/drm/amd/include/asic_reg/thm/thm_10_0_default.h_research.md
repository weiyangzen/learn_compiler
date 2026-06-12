# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/thm/thm_10_0_default.h

## Purpose

This header defines default reset values for THM 10.0 registers in AMDGPU. It documents the expected initial values for thermal-monitor, thermal-interrupt, SMBus/SBI/SBRMI, and remote temperature monitor registers in the `thm_thm_SmuThmDec` address block.

It is the default-value companion to THM 10.0 offset and shift/mask headers. Consumers can use these constants for initialization checks, register programming baselines, or generated register documentation.

## Important APIs/Data Structures

- Header guard: `_thm_10_0_DEFAULT_HEADER`.
- Default macros use the generated pattern `mm<REGISTER>_DEFAULT`.
- Thermal controller defaults include:
  - `mmTHM_TCON_CUR_TMP_DEFAULT` as `0x00000000`.
  - `mmTHM_TCON_HTC_DEFAULT` as `0x00004000`.
  - `mmTHM_TCON_THERM_TRIP_DEFAULT` as `0x00000001`.
  - `mmTHM_GPIO_PROCHOT_CTRL_DEFAULT` as `0x000000f9`.
  - `mmTHM_THERMAL_INT_CTRL_DEFAULT` as `0x0fff0078`.
- TMON0 data defaults cover `RDIL0` through `RDIL15`, `RDIR0` through `RDIR15`, interrupt data, control, control2, debug, coefficient, and configuration registers.
- Additional thermal status/control defaults include die temperature registers, software temperature, `CG_MULT_THERMAL_CTRL`, `CG_MULT_THERMAL_STATUS`, and `CG_THERMAL_RANGE`.
- SBI/SMBus/SBRMI defaults cover register address/data, timing, alert, control/command/data registers, core enable/status, APIC/MCE status, block read/write command controls, timing controls, trigger control, and UDID controls.
- Remote monitor range defaults cover `THM_TMON0_REMOTE_START/END` through `THM_TMON3_REMOTE_START/END`.

There are no functions, structs, enums, or register offsets in this file.

## Control Flow

The header has no executable control flow. Its constants are normally consumed as comparison values or initialization literals. A consumer might read a THM register, compare it against the corresponding `_DEFAULT`, or write a known default before applying runtime configuration.

The actual sequencing for thermal setup is external: program thresholds and interrupt control, configure TMON coefficients and monitor ranges, then enable or service status paths. This file only supplies the expected reset values for those registers.

## Dependencies

There are no direct includes. The defaults depend on matching THM 10.0 register names from `thm_10_0_offset.h`; the macro names align with the same `mm...` register namespace. For field-level interpretation, a consumer also needs the matching THM 10.0 shift/mask definitions, which are not part of this work item.

## Integration Points

These defaults integrate with thermal management, PROCHOT control, hardware thermal trip behavior, thermal interrupt programming, TMON sensor configuration, SMBus/SBI sideband access, SBRMI remote management, and remote temperature monitor address ranges.

The file can also serve generated register-dump tooling: a dump can compare current register values against these defaults to highlight driver-programmed or hardware-updated state.

## Risks

- Defaults are hardware-generation specific. Reusing THM 10.0 default values for another THM generation can produce incorrect initialization or false diagnostics.
- Many status and data registers default to zero but may legitimately change immediately after hardware starts sampling sensors or handling sideband traffic.
- Some nonzero defaults encode multiple fields, such as interrupt control and SMBus timing values. Without the matching shift/mask header, changing these values by hand is error-prone.
- Default values do not imply that software should write them unconditionally; some registers may be read-only, status-only, or require ordered programming.

## Test/Build Signals

Build validation is limited to successful macro resolution by consumers. Runtime validation requires hardware register dumps near reset or early initialization, thermal sensor readings, interrupt threshold behavior, PROCHOT/thermal trip behavior, SMBus/SBI access timing, and SBRMI transactions. Differences from defaults should be interpreted with awareness that live thermal and sideband status registers can change after reset.
