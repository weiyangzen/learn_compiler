# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/thm/thm_13_0_2_offset.h

## Purpose
This generated AMDGPU header maps the THM 13.0.2 thermal-management register block to offsets and base-index constants. It describes the address layout for the `thm_thm_SmuThmDec` block at base address `0x59800`, covering core thermal controls, sensor data, fan and pump controls, local thermal aggregation, power management, SBRMI/SBTSI/SMBus sideband registers, and remote TMON windows.

## Important APIs/Data Structures
- Header guard: `_thm_13_0_2_OFFSET_HEADER`.
- Register offset macro pattern: `reg<REGISTER>` gives the register offset, and `reg<REGISTER>_BASE_IDX` gives the register base index.
- The file comments identify address block `thm_thm_SmuThmDec` and base address `0x59800`.
- Core THM offsets include `regTHM_TCON_CUR_TMP`, `regTHM_TCON_HTC`, `regTHM_TCON_THERM_TRIP`, `regTHM_CTF_DELAY`, GPIO controls, `regTHM_THERMAL_INT_ENA`, `regTHM_THERMAL_INT_CTRL`, and `regTHM_THERMAL_INT_STATUS`.
- Sensor offsets include `regTHM_TMON0_RDIL0_DATA` through `regTHM_TMON0_RDIL15_DATA`, `regTHM_TMON0_RDIR0_DATA` through `regTHM_TMON0_RDIR15_DATA`, `regTHM_TMON1_*` RDIL/RDIR data windows, `regTHM_TMON0_INT_DATA`, `regTHM_TMON1_INT_DATA`, and die/software temperature registers.
- Control and aggregation offsets include `regTHM_TMON0_CTRL`, `regTHM_TMON0_CTRL2`, `regTHM_TMON_CONFIG`, `regTHM_TMON_CONFIG2`, `regTHM_TMON0_COEFF`, `regTHM_TMON1_COEFF`, and `regTHM_TCON_LOCAL0` through `regTHM_TCON_LOCAL15`.
- Fan and pump offsets include `regCG_FDO_CTRL0`, `regCG_FDO_CTRL1`, `regCG_FDO_CTRL2`, `regCG_TACH_CTRL`, `regCG_TACH_STATUS`, `regCG_THERMAL_STATUS`, `regCG_PUMP_CTRL*`, `regCG_PUMP_TACH_*`, and `regCG_PUMP_STATUS`.
- Sideband and remote-window offsets include `regSBTSI_REMOTE_TEMP`, `regSBRMI_*`, `regSMBUS_*`, and `regTHM_TMON0_REMOTE_START/END` through `regTHM_TMON2_REMOTE_START/END`.

## Control Flow
There is no executable control flow. The consumer flow is address selection: driver code chooses one of these `reg*` offsets, passes it through the correct AMDGPU register-access macro for the THM 13.0.2 address space, and combines the raw register value with a companion shift/mask header to manipulate individual fields.

## Dependencies
- Depends only on C preprocessor inclusion.
- Intended to pair with the THM 13.0.2 shift/mask definitions for field-level access.
- Assumes all listed registers have base index `0`, as every `_BASE_IDX` macro in this file is `0`.
- The numeric offsets are meaningful relative to the generated THM 13.0.2 block and its base address; they are not portable across unrelated IP versions.

## Integration Points
- AMDGPU thermal setup can use the `THM_TCON_*`, interrupt, GPIO, and CTF-delay offsets for thermal control, trip, PROCHOT, and interrupt configuration.
- Sensor collection paths can iterate or individually access TMON RDIL/RDIR registers, internal TMON data, die temperatures, software temperature, and aggregate `CG_MULT_THERMAL_STATUS`.
- Fan and pump management can access PWM, tachometer, thermal status, pump control, pump tachometer, and pump status registers.
- Local thermal aggregation and calibration code can access `THM_TCON_LOCAL*`, `THM_TMON_CONFIG*`, and coefficient registers.
- Platform-management code can access SBRMI/SBTSI/SMBus and remote TMON windows for sideband thermal reporting and control.

## Risks
- Register offsets are hardware-generation specific; using this 13.0.2 map for another THM generation can cause silent misreads or unsafe writes.
- The file exposes a broad register surface, including sideband and remote windows, but does not state access ordering, polling requirements, reset values, or read/write side effects.
- The `reg` prefix differs from `mm`-prefixed headers used in other generated AMD register maps; consumers must choose register access helpers compatible with this naming and address space.
- TMON and local-register ranges are repetitive and nontrivial; off-by-one mistakes while iterating derived addresses can select a different diode, remote sensor, or local status register.
- Offsets alone cannot validate field encodings, units, or reserved bits; they must be used with the correct companion field definitions and hardware knowledge.

## Test/Build Signals
- Compile-time signals include unresolved `reg*` macros in THM 13.0.2 consumers or conflicts if an incompatible generated register header is included.
- Runtime validation should include successful reads from core THM status registers, plausible TMON/die/software temperatures, working thermal interrupts, and fan/pump behavior matching expected hardware responses.
- Sideband register smoke tests should check command/status progression and timeout handling, since address mistakes there may appear as stalled SBRMI/SMBus transactions rather than immediate build failures.
