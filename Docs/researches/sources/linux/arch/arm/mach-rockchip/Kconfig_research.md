# Research: sources/linux/arch/arm/mach-rockchip/Kconfig

## Purpose
Defines the top-level ARM Rockchip machine option and selects the common subsystems required by RK29xx/RK3xxx-era SoCs.

## Important APIs/Data Structures
- `config ARCH_ROCKCHIP` is the only local symbol.
- It selects pinctrl, reset-controller support, AMBA, GIC, L2 cache, GPIO, architected timer support, SCU/TWD for SMP, regulator support, the Rockchip timer, and `PM`.

## Control Flow
Declarative only. Enabling `ARCH_ROCKCHIP` makes the rest of the machine directory buildable and ensures the kernel brings in the infrastructure used by `rockchip.c`, `platsmp.c`, and `pm.c`.

## Dependencies
Depends on `ARCH_MULTI_V7` and many generic ARM subsystems it selects.

## Integration Points
This symbol drives the local `Makefile` object selection and is the configuration root for all Rockchip ARM machine code in this subset.

## Risks
The broad select list means config mistakes here have wide blast radius. Missing one dependency would usually fail later in boot, not at Kconfig time.

## Test/Build Signals
Build signals are visibility of `ARCH_ROCKCHIP` and successful inclusion of Rockchip machine objects under the expected configs.
