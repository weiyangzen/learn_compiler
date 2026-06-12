# Research: sources/linux/arch/arc/kernel/reset.c

## Purpose
Provides ARC machine halt, restart, and poweroff hooks.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
`machine_halt()` issues a `flag 1`, `machine_restart()` currently logs and falls back to halt, and `machine_power_off()` also halts. `pm_power_off` is exported for platform assignment.

## Dependencies
- Includes: <linux/kernel.h>, <linux/printk.h>, <linux/reboot.h>, <linux/pm.h>

## Integration Points
Called by generic reboot and power-management code.

## Risks
Restart is intentionally incomplete here, so platform support must override or extend behavior for real reset semantics.

## Test/Build Signals
Exercised only during reboot/halt/poweroff paths; compile-time signal is the exported `pm_power_off` hook.
