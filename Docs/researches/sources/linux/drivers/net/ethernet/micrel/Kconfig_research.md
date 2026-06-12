# Research: sources/linux/drivers/net/ethernet/micrel/Kconfig

## Purpose

This Kconfig file defines the kernel configuration menu for Micrel Ethernet device drivers. It gates visibility of Micrel-specific driver options and declares dependencies and selected helper subsystems for supported Micrel devices.

## Important APIs/Data Structures

- `config NET_VENDOR_MICREL` is the vendor menu switch. It defaults to `y` and controls whether specific Micrel driver questions are shown.
- `config KS8842` enables the KSZ8841/KS8842 generic bus platform driver and depends on `HAS_IOMEM && DMA_ENGINE`.
- `config KS8851` enables the SPI KS8851 driver and depends on `SPI` and optional PTP support.
- `config KS8851_MLL` enables the memory-mapped/multiplexed KS8851 platform driver and depends on `HAS_IOMEM` and optional PTP support.
- `config KSZ884X_PCI` enables the PCI KSZ8841/KSZ8842 driver and depends on `PCI`.

## Control Flow

Kconfig evaluation first presents the vendor option if its broad dependency expression is satisfied. When `NET_VENDOR_MICREL` is enabled, each child driver option becomes visible only if its own bus or memory dependency is satisfied. Selected symbols such as `MII`, `CRC32`, `EEPROM_93CX6`, `PHYLIB`, and `MICREL_PHY` are enabled automatically for drivers that require them.

## Dependencies

The file depends on Kconfig symbols for memory-mapped I/O, DMA engine, SPI, PCI, and optional PTP clock support. It selects common networking support symbols used by the corresponding Micrel driver sources.

## Integration Points

- The Micrel `Makefile` consumes `CONFIG_KS8842`, `CONFIG_KS8851`, `CONFIG_KS8851_MLL`, and `CONFIG_KSZ884X_PCI` to decide which objects to build.
- The top-level Ethernet vendor menu includes this file as part of network driver configuration.
- Selected PHY and EEPROM symbols pull in support used by the compiled driver objects.

## Risks

- The vendor dependency expression is broad and partly redundant. Tightening it could hide valid bus-specific drivers; loosening child dependencies could allow impossible builds.
- `select` bypasses dependency prompts, so selected symbols must be safe to force for the target driver.
- Help text and module names must stay aligned with Makefile object outputs.

## Test/Build Signals

- Kconfig tests should verify each driver can be selected only when its bus dependencies are enabled.
- Build tests should cover built-in and module variants for KS8842, KS8851 SPI, KS8851 MLL, and KSZ884X PCI.
- `make oldconfig` or menuconfig should show Micrel child options only under `NET_VENDOR_MICREL`.
