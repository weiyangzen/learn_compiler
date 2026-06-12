# Research: sources/linux/arch/arm/mach-rockchip/pm.h

## Purpose
Defines the shared bootdata symbols and RK3288 PMU/SGRF register constants used by Rockchip suspend and resume code.

## Important APIs/Data Structures
- Declares exported bootdata words such as `rkpm_bootdata_cpusp`, `rkpm_bootdata_cpu_code`, `rkpm_bootdata_l2ctlr_f`, `rkpm_bootdata_l2ctlr`, `rkpm_bootdata_ddr_code`, `rkpm_bootdata_ddr_data`, and `rk3288_bootram_sz`.
- Declares `rockchip_slp_cpu_resume()` and `rockchip_suspend_init()`.
- Defines RK3288 PMU and SGRF register offsets and the `enum rk3288_pwr_mode_con` / `enum rk3288_pwr_mode_con1` bit positions used in `pm.c`.

## Control Flow
There is no direct runtime flow. The header gives `pm.c` and `sleep.S` a common view of where bootdata lives and how suspend mode bits are encoded.

## Dependencies
Local to the Rockchip machine directory, with conditional compilation around `CONFIG_PM_SLEEP`.

## Integration Points
Included by `pm.c` and used conceptually by the SRAM resume blob in `sleep.S`.

## Risks
The header encodes hardware register layout. Any mismatch between these offsets/enums and the actual RK3288 PMU/SGRF hardware will break suspend.

## Test/Build Signals
Compile-time validation comes from the suspend objects. Runtime validation is successful RK3288 suspend entry and resume using the shared bootdata fields.
