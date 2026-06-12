# Research: sources/linux/drivers/net/can/m_can/Makefile

## Purpose
This Makefile maps the M_CAN Kconfig symbols to kernel objects. It builds the common Bosch M_CAN class and the supported PCI, platform, and TCAN4x5x SPI transport modules.

## Important APIs/data structures
The key build variables are `obj-$(CONFIG_CAN_M_CAN)`, `obj-$(CONFIG_CAN_M_CAN_PCI)`, `obj-$(CONFIG_CAN_M_CAN_PLATFORM)`, and `obj-$(CONFIG_CAN_M_CAN_TCAN4X5X)`. The composite module `tcan4x5x.o` is assembled from `tcan4x5x-core.o` and `tcan4x5x-regmap.o` through `tcan4x5x-objs`.

## Control flow
During kbuild, enabled symbols append their objects to the directory object list. The common `m_can.o` is built when `CAN_M_CAN` is enabled. PCI and platform glue build as separate objects. The TCAN4x5x symbol creates a composite object so the SPI probe/control code and custom regmap bus code link together as one driver.

## Dependencies
The Makefile depends on `Kconfig` to ensure the common class and bus-specific dependencies are selected coherently. Source-level dependencies include `m_can.h` for all transports and `tcan4x5x.h` between the TCAN core and regmap implementation.

## Integration points
This file is consumed by the parent CAN driver Makefile. Its object names define module names: `m_can`, `m_can_pci`, `m_can_platform`, and `tcan4x5x`. The composite object allows `tcan4x5x_regmap_init()` to be linked privately with the TCAN SPI driver.

## Risks
If `tcan4x5x-objs` omits either component, probe will fail to link or the regmap initializer will be unresolved. If a transport is enabled without `m_can.o`, exported class symbols would be missing; the Kconfig nesting is what prevents that. Object naming also matters for module autoload and `KBUILD_MODNAME` used by drivers.

## Test/build signals
Build checks should verify all four symbols as modules and built-ins. `modinfo` or build artifacts should show a single `tcan4x5x` module containing both TCAN source objects, plus separate modules for PCI and platform transports when configured as `m`.
