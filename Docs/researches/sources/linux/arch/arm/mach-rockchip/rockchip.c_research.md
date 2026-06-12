# Research: sources/linux/arch/arm/mach-rockchip/rockchip.c

## Purpose
Defines the ARM DT machine descriptor for Rockchip SoCs and provides early timer initialization plus a hook to install suspend support.

## Important APIs/Data Structures
- `rockchip_timer_init()` performs the RK3288 timer7 bring-up workaround before `of_clk_init()` and `timer_probe()`.
- `rockchip_dt_init()` is the machine init hook that calls `rockchip_suspend_init()`.
- `rockchip_board_dt_compat[]` lists the DT compatibles handled by this machine descriptor.
- `DT_MACHINE_START(ROCKCHIP_DT, "Rockchip (Device Tree)")` is the registration point.

## Control Flow
When a listed DT compatibility matches, the machine descriptor runs `rockchip_timer_init()` during early time init. That function conditionally maps the RK3288 timer block, starts timer7 if firmware left it disabled, then continues with standard OF clock/timer probing. Later `rockchip_dt_init()` installs the suspend backend.

## Dependencies
Depends on OF machine matching, clock and timer frameworks, MMIO mapping, and the local PM initialization header.

## Integration Points
This file is the top of the Rockchip ARM machine stack: it selects the machine at boot, hands off suspend setup to `pm.c`, and relies on the generic ARM DT boot flow for the rest.

## Risks
The RK3288 timer workaround is hardware-specific and runs very early. If the physical address or register expectations change, timekeeping can fail before most diagnostics are available.

## Test/Build Signals
Built whenever `CONFIG_ARCH_ROCKCHIP` is enabled. Signals include correct DT machine match, working timer initialization, and suspend support registration on RK3288 systems.
