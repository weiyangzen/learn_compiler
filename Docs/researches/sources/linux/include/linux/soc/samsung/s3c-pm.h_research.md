# Research: sources/linux/include/linux/soc/samsung/s3c-pm.h

## Purpose
Provides legacy Samsung S3C/Exynos PM debug and suspend memory-check hooks.

## Important APIs/Data Structures
`S3C_PMDBG()` maps to `pr_debug`. UART save/restore helpers are inline no-ops. With `CONFIG_SAMSUNG_PM_CHECK`, memory check functions are declared; otherwise prepare/restore/cleanup/store hooks are no-op macros.

## Control Flow
Suspend code can call PM check hooks around sleep to snapshot and verify memory. Debug logging uses `S3C_PMDBG()`.

## Dependencies
Depends on Linux types and optional Samsung PM check implementation.

## Integration Points
Legacy Samsung suspend/resume code uses these hooks without local Kconfig conditionals.

## Risks
Most helpers are no-ops unless PM check is enabled, so tests relying on memory checking must verify config. Debug output depends on dynamic debug/log level.

## Test/Build Signals
Build signals include Samsung PM check enabled/disabled configs. Runtime signals include PM check detecting corruption when enabled and suspend/resume working with no-op hooks when disabled.
