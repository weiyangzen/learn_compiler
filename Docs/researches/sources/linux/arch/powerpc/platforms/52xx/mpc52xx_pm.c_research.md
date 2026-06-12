# Research: sources/linux/arch/powerpc/platforms/52xx/mpc52xx_pm.c

## Purpose
This file provides generic MPC52xx standby/deep-sleep suspend support. It maps IMMR resources, programs wakeup GPIO policy, copies low-level suspend code to SRAM, and coordinates entry/exit for the shared `PM_SUSPEND_STANDBY` path.

## Important APIs/Data Structures
Mapped pointers include `mbar`, `sdram`, `cdm`, `intr`, `gpiow`, and `sram`. `struct mpc52xx_suspend mpc52xx_suspend` carries board-specific prepare/finish callbacks. Exported helpers are `mpc52xx_set_wakeup_gpio()`, `mpc52xx_pm_prepare()`, `mpc52xx_pm_enter()`, `mpc52xx_pm_finish()`, and `mpc52xx_pm_init()`.

## Control Flow
Suspend validation accepts only standby. Prepare maps the IMMR window, computes fixed register offsets, and calls the board’s `board_suspend_prepare()` hook to define wakeup policy. Enter masks PIC interrupts, saves SRAM, copies low-level suspend code into SRAM, constrains clocks, installs a temporary cached IRQ handler, and calls `mpc52xx_deep_sleep()` from assembly. On resume it restores the IRQ handler, power state, clocks, SRAM, and PIC mask. Finish runs the optional board resume hook and unmaps the IMMR.

## Dependencies
Depends on OF resource lookup, low-level assembly in `mpc52xx_sleep.S`, cache helpers, and board callbacks installed by files like `efika.c` or `lite5200.c`.

## Integration Points
Board files call `mpc52xx_pm_init()` and populate `mpc52xx_suspend.board_suspend_prepare` and optionally `board_resume_finish`.

## Risks
This path assumes a board-specific wake source exists and will be configured correctly; otherwise prepare aborts. It also overwrites SRAM and a cached IRQ handler region temporarily, making resume correctness sensitive to exact assembly/C coordination.

## Test/Build Signals
Build signals are successful registration of `platform_suspend_ops` and linkage against the assembly symbols. Runtime signals include errors mapping IMMR, missing wakeup strategy alerts, and actual successful resume from standby.
