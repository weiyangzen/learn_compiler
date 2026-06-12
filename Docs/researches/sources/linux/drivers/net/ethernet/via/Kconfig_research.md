# Research: sources/linux/drivers/net/ethernet/via/Kconfig

## Purpose
This Kconfig fragment exposes VIA Ethernet drivers, including the Rhine Fast Ethernet family and Velocity Gigabit family.

## Important APIs/Data Structures
`NET_VENDOR_VIA` is the vendor menu gate and defaults to `y`. `VIA_RHINE` is a tristate for Rhine-I/II/III devices with PCI or OpenFirmware platform support and selects `CRC32` and `MII`. `VIA_RHINE_MMIO` is a boolean tuning option that makes Rhine use MMIO instead of PIO. `VIA_VELOCITY` is a tristate for Velocity adapters and selects `CRC32`, `CRC_CCITT`, and `MII`.

## Control Flow
Configuration is declarative. The vendor symbol controls visibility. `VIA_RHINE` is available when the PCI/platform and I/O/DMA requirements are met. `VIA_RHINE_MMIO` appears only with Rhine enabled. `VIA_VELOCITY` is available for PCI or OF-addressed platform devices with DMA support.

## Dependencies
Rhine depends on `PCI` or `(OF_IRQ && GENERIC_PCI_IOMAP)`, on `PCI || ARCH_VT8500 || COMPILE_TEST`, `HAS_IOPORT`, and `HAS_DMA`. Velocity depends on `PCI || (OF_ADDRESS && OF_IRQ)` and `HAS_DMA`. Both select MII and CRC helpers; Velocity also selects `CRC_CCITT` for WOL hashing.

## Integration Points
The symbols are consumed by the adjacent Makefile to build `via-rhine.o` and `via-velocity.o`. The dependencies match the source files' PCI/platform probe paths, MII ioctl/ethtool support, DMA ring usage, and CRC-based multicast/WOL handling.

## Risks
Rhine's dependency set is more constrained than Velocity because it requires I/O port support even when platform probing is present. The MMIO option changes low-level access behavior, so misconfiguration can expose hardware/firmware differences. Compile-test coverage depends on the selected architecture satisfying the declared low-level I/O and DMA requirements.

## Test/Build Signals
Useful checks include `CONFIG_VIA_RHINE=m`, `CONFIG_VIA_RHINE_MMIO=y`, and `CONFIG_VIA_VELOCITY=m` builds. Kconfig tests should verify Velocity remains available for OF address/IRQ platform builds and that Rhine is unavailable without `HAS_IOPORT` or `HAS_DMA`.
