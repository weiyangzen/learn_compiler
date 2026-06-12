# Research: sources/linux/drivers/media/pci/netup_unidvb/netup_unidvb.h

## Purpose
`netup_unidvb.h` is the shared hardware and driver-state contract for the NetUP Universal DVB PCIe driver.

## Important APIs/Data Structures
It defines driver name/version, vendor/revision constants, interrupt register offsets and masks, `enum netup_hw_rev`, `struct netup_dma`, `enum netup_i2c_state`, `struct netup_i2c`, `struct netup_ci_state`, forward declaration of `struct netup_spi`, and top-level `struct netup_unidvb_dev`. It also declares registration, interrupt, CI, and SPI helper functions.

## Control Flow
Core code uses this header to allocate one device state containing PCI/MMIO, DVB adapters/frontends, DMA channels, I2C controllers, CI slots, SPI, locks, and IRQ mask state. Interrupt handling dispatches to `netup_i2c_interrupt`, `netup_spi_interrupt`, and `netup_ci_interrupt` based on the defined masks.

## Dependencies
It depends on Linux PCI, interrupt, I2C, SPI, mutex/spinlock/waitqueue, and DVB adapter/frontend/CA types.

## Integration Points
The header ties together NetUP core, I2C, SPI, and CI implementation files listed in the Makefile.

## Risks
Interrupt bit definitions and shared state layout are central; mismatches can break DMA, I2C, SPI flash, or CAM handling. Locking must protect shared IRQ and bus state.

## Test/Build Signals
Build validates cross-object type/function consistency. Runtime signals include successful PCI probe, I2C/SPI registration, DVB adapters/frontends, CI interrupts, and clean unregister paths.
