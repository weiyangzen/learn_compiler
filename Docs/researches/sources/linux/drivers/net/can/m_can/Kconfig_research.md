# Research: sources/linux/drivers/net/can/m_can/Kconfig

## Purpose
This Kconfig file declares the build-time configuration for the Bosch M_CAN driver family. It separates the common M_CAN class driver from PCI, memory-mapped platform, and TI TCAN4x5x SPI transports.

## Important APIs/data structures
The important symbols are `CAN_M_CAN`, `CAN_M_CAN_PCI`, `CAN_M_CAN_PLATFORM`, and `CAN_M_CAN_TCAN4X5X`. `CAN_M_CAN` is a `menuconfig` tristate and selects `CAN_RX_OFFLOAD`, because the class driver supports peripheral transports that feed receive packets through CAN RX offload. The child symbols are visible only inside `if CAN_M_CAN`.

## Control flow
Kconfig evaluation first enables the common framework through `CAN_M_CAN`. If selected, users can independently select a PCI bus driver, an I/O-mapped platform driver, or the SPI TCAN4x5x driver. The PCI option depends on `PCI`; the platform option depends on `HAS_IOMEM`; the TCAN4x5x option depends on `SPI` and selects `REGMAP_SPI`.

## Dependencies
This file depends on the surrounding CAN driver Kconfig menu to source it. It expresses dependencies on generic kernel subsystems rather than including code: PCI for `m_can_pci.c`, I/O memory for `m_can_platform.c`, SPI and regmap SPI for `tcan4x5x-*`, and CAN RX offload for the common class.

## Integration points
The symbols are consumed by `sources/linux/drivers/net/can/m_can/Makefile` to decide which objects become built-in or modules. They also influence compile coverage for exported M_CAN class APIs used by the transport drivers.

## Risks
If `CAN_M_CAN` is not selected, child drivers cannot be selected even if their bus dependencies exist. If a new transport needs the common class but is added outside the `if CAN_M_CAN` block, the build can miss `m_can.o`. The TCAN option relies on `REGMAP_SPI`; dropping that select would break compilation or probe.

## Test/build signals
Configuration tests should cover `CAN_M_CAN=m` with each child as a module, built-in combinations, and dependency pruning when PCI/SPI/HAS_IOMEM are unavailable. Expected build outputs are `m_can.o`, `m_can_pci.o`, `m_can_platform.o`, and the composite `tcan4x5x.o` when their symbols are enabled.
