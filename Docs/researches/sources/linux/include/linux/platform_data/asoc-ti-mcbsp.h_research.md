# Research: sources/linux/include/linux/platform_data/asoc-ti-mcbsp.h

## Purpose
Defines platform data for TI OMAP McBSP audio/serial-port instances.

## Important APIs/Data Structures
`struct omap_mcbsp_ops` provides request/free hooks by instance ID. `struct omap_mcbsp_platform_data` stores ops, buffer size, register size/step, wakeup and CCR feature flags, and a `force_ick_on()` clock callback. `omap3_mcbsp_init_pdata_callback()` initializes pdata callbacks.

## Control Flow
Platform setup initializes McBSP data; drivers call request/free hooks, use register layout fields for access spacing, and force interface clock state when required.

## Dependencies
Includes `linux/spinlock.h` and `linux/clk.h`; uses `u16`, `u8`, `bool`, and `struct clk`.

## Integration Points
Used by OMAP McBSP controller and ASoC paths, clock management, wakeup handling, and platform resource callbacks.

## Risks
Incorrect `reg_size` or `reg_step` corrupts register access. Clock-force callbacks must match platform clocking or low-power entry can fail.

## Test/Build Signals
Build OMAP McBSP audio support. Runtime validation should cover request/free, playback/capture, wakeup from idle, and register access on each instance type.
