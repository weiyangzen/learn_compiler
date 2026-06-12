# Research: sources/linux/arch/sh/drivers/platform_early.c

## Purpose
Early platform-device registration helper for SH. It lets architecture code expose platform devices before the full driver core is available.

## Important APIs/Data Structures
- Functions or entry points: `platform_match_id`, `platform_match`, `device_pm_init_common`, `pm_runtime_early_init`, `sh_early_platform_driver_register`, `sh_early_platform_add_devices`, `sh_early_platform_driver_register_all`, `sh_early_platform_match`, ....

## Control Flow
The main flow is organized around `platform_match_id`, `platform_match`, `device_pm_init_common`, `pm_runtime_early_init`, `sh_early_platform_driver_register`, `sh_early_platform_add_devices`, .... Callers enter through the public or static helper functions, which then touch registers, fill descriptor structures, or defer to architecture callbacks depending on the file's role.

## Dependencies
- Included headers: `<asm/platform_early.h>`, `<linux/mod_devicetable.h>`, `<linux/pm.h>`.
- Observed subsystem dependencies: `platform-device registration`.

## Integration Points
- Bridges architecture setup code with the generic platform bus before normal driver initialization is fully available.
- Call-level integration is visible through symbols such as `platform_match_id`, `platform_match`, `device_pm_init_common`, `pm_runtime_early_init`, `sh_early_platform_driver_register`, ....

## Risks
- The file operates close to architecture or board setup boundaries, so failures usually appear early and affect system-wide bring-up rather than isolated features.

## Test/Build Signals
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.
