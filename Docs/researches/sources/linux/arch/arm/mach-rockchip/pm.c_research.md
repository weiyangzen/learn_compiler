# Research: sources/linux/arch/arm/mach-rockchip/pm.c

## Purpose
Provides Rockchip RK3288 suspend-to-RAM support, including PMU/SGRF/GRF programming, boot SRAM preparation, and resume register restoration.

## Important APIs/Data Structures
- `struct rockchip_pm_data` couples a compatible match with an init routine.
- Core helpers are `rk3288_l2_config()`, `rk3288_config_bootdata()`, `rk3288_slp_disable_osc()`, `rk3288_slp_mode_set()`, and `rk3288_slp_mode_set_resume()`.
- Suspend entry points are `rockchip_lpmode_enter()`, `rk3288_suspend_prepare()`, `rk3288_suspend_enter()`, `rk3288_suspend_finish()`, `rk3288_suspend_init()`, and the public `rockchip_suspend_init()`.
- Global state tracks mapped boot SRAM plus PMU, SGRF, and GRF regmaps and the saved suspend register values.

## Control Flow
Initialization discovers the RK3288 PMU/GRF/SGRF blocks, maps the PMU SRAM, fills the bootdata consumed by `sleep.S`, and installs platform suspend ops. Suspend prepare delegates regulator setup, `rk3288_suspend_enter()` disables FIQs, programs wake and low-power mode bits, calls `cpu_suspend()`, then restores saved PMU/SGRF state on resume. The SRAM resume blob resumes execution via the physical `cpu_resume` address set during init.

## Dependencies
Depends on DT-compatible syscon nodes, regmap, regulator suspend helpers, ARM cache/TLB/suspend primitives, and shared declarations from `pm.h`.

## Integration Points
Called from `rockchip.c` during DT machine init. It also integrates with the resume blob in `sleep.S` through the exported bootdata symbols and with the generic ARM suspend framework through `platform_suspend_ops`.

## Risks
This implementation is RK3288-specific and uses hard-coded PMU timing values, wake-source choices, and GRF register offsets. Wrong boot SRAM mapping or stale low-power bit definitions would brick suspend/resume immediately.

## Test/Build Signals
Built only with `CONFIG_PM_SLEEP`. Runtime signals are successful installation of suspend ops on RK3288 DT systems and working suspend/resume without regulator or PMU errors in the log.
