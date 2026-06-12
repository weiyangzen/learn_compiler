# Research: sources/linux/drivers/memory/samsung/exynos-srom.c

## Purpose
This file implements the Samsung Exynos SROM controller platform driver. It configures external static-memory banks from child device-tree nodes, saves/restores SROM registers across suspend, and populates configured child devices.

## Important APIs and Data Structures
`struct exynos_srom` holds the device, controller MMIO base, and an allocated register-dump table. `struct exynos_srom_reg_dump` stores an offset/value pair for suspend state. `exynos_srom_offsets[]` identifies the saved registers: `BW` and `BC0` through `BC3`.

Important internal functions are `exynos_srom_alloc_reg_dump()`, `exynos_srom_configure_bank()`, `exynos_srom_probe()`, `exynos_srom_save()`, `exynos_srom_restore()`, `exynos_srom_suspend()`, and `exynos_srom_resume()`.

## Control Flow
Probe requires an OF node, allocates `struct exynos_srom`, maps the first platform resource, stores driver data, and allocates a register dump table. It then iterates each child node and calls `exynos_srom_configure_bank()`.

Bank configuration reads `reg`, optional `reg-io-width`, optional `samsung,srom-page-mode`, and mandatory six-element `samsung,srom-timing`. It converts the bank number into a packed `BW` bit offset, programs byte enable and optional 16-bit width, then writes packed timing/page-mode fields into the corresponding `BCx` register.

If any child bank configuration fails, probe returns success but skips `of_platform_populate()`, preserving only suspend/resume register handling. If all child banks decode, probe populates child devices under the SROM node. Suspend copies configured registers into the dump table; resume writes them back.

## Dependencies
The driver uses OF child iteration and platform population, platform resource MMIO mapping, relaxed MMIO accessors, managed allocation for the main private structure, and ordinary allocation for the register dump table. Register constants come from `exynos-srom.h`.

## Integration Points
The OF compatible is `samsung,exynos4210-srom`. Child nodes describe banks and are populated as child platform devices after successful configuration. PM integration uses `SIMPLE_DEV_PM_OPS`, and the driver is registered built-in through `builtin_platform_driver()`.

## Risks
`exynos_srom_alloc_reg_dump()` uses non-managed allocation, and this built-in driver has no remove path, so it relies on built-in lifetime. The bank number is multiplied by four and used for both packed `BW` shift and `BC0 + bank` offset; invalid high bank values are not explicitly range-checked here. A single malformed child suppresses all child population while still probing successfully, which can hide device availability issues.

## Test and Build Signals
Build requires `CONFIG_EXYNOS_SROM`. Probe should map the controller and produce child devices only when every child has valid `reg` and `samsung,srom-timing` properties. Suspend/resume testing should confirm `BW` and `BC0`-`BC3` values are restored. Device-tree validation should exercise 8-bit and 16-bit `reg-io-width` cases and page-mode timing.
