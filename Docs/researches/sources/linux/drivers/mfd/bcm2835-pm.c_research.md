# Research: sources/linux/drivers/mfd/bcm2835-pm.c

## Purpose
Provides the Broadcom BCM2835/BCM2711/BCM2712 PM MFD parent. It maps PM and optional ASB register regions and creates watchdog and, when supported, power-domain children.

## Important APIs/Data Structures
- `bcm2835_pm_devs[]` registers `bcm2835-wdt`.
- `bcm2835_power_devs[]` registers `bcm2835-power`.
- `bcm2835_pm_get_pdata()` supports both named resources (`pm`, `asb`, `rpivid_asb`) and older positional DT bindings.
- `bcm2835_pm_probe()` stores SoC match data and registers children.

## Control Flow
Probe allocates `struct bcm2835_pm`, records SoC type, maps PM resources using either new or legacy binding style, always registers the watchdog child, and registers the power child when ASB registers exist or the SoC is BCM2712.

## Dependencies
Depends on platform resources, OF match data, MFD core, MMIO mapping helpers, and `linux/mfd/bcm2835-pm.h`.

## Integration Points
The watchdog and power-domain child drivers share the parent mapped register pointers and SoC type through driver data. The binding compatibility path preserves old DTB support.

## Risks
Optional ASB mappings are allowed to fail to NULL, which controls whether power domains are exposed. Incorrect SoC match data can expose or hide `bcm2835-power`. The old positional resource path must stay compatible with existing device trees.

## Test/Build Signals
Build with BCM2835 PM MFD, watchdog, and power-domain support. Runtime checks include both old and named-resource DT layouts, watchdog child creation, power child creation only on supported mappings/SoCs, and valid MMIO access by children.
