# Research: sources/linux/drivers/spi/spi-microchip-core-spi.c

## Purpose
`spi-microchip-core-spi.c` implements a driver for the Microchip FPGA soft CoreSPI controller in Motorola mode. It performs polling FIFO transfers while using interrupts primarily for error detection.

## Important APIs/data structures
- `struct mchp_corespi` stores MMIO base, clock, TX/RX pointers, clock divider, IRQ, remaining lengths, and FIFO depth.
- Helpers read/write FIFOs, enable/disable interrupts, set chip select, initialize the controller, and compute the clock divider.
- SPI callbacks are `mchp_corespi_setup`, `mchp_corespi_set_cs`, and `mchp_corespi_transfer_one`.

## Control flow
Probe allocates a host, reads DT properties for `num-cs`, `microchip,protocol-configuration`, `microchip,motorola-mode`, `microchip,frame-size`, `microchip,ssel-active`, and `fifo-depth`, validates that only supported Motorola/8-bit/ssel-active configuration is used, maps registers, requests a shared IRQ, enables the clock, initializes master mode and interrupts, then registers the controller. Transfers set the clock divider, store TX/RX buffers and lengths, then repeatedly write up to FIFO depth and read the same count until complete, finalizing the current transfer synchronously.

## Dependencies
The driver depends on platform/OF, clocks, shared IRQs, SPI core, and MMIO byte accessors. Source-visible module wiring uses `module_platform_driver(mchp_corespi_driver)` and `MODULE_DEVICE_TABLE(of, mchp_corespi_dt_ids)`.

## Integration points
The OF compatible is `microchip,corespi-rtl-v5`; the platform driver is named `microchip-corespi`. Native CS supports up to 8 lines and can also use GPIO descriptors. Mode bits are fixed to the hardware-configured Motorola mode.

## Risks
Only Motorola protocol is supported, and the driver rejects non-8-bit hardware frame-size even though the SPI host advertises 4-32 bits-per-word. FIFO operations are polling loops and may spin if hardware status never changes. Native active-high CS is unsupported in Motorola mode unless a CS GPIO is used. `microchip,ssel-active` is required to keep CS asserted across FIFO-empty gaps.

## Test/build signals
Source-level build signals include the platform-driver declaration, OF table export, module metadata, and no unresolved references in the CoreSPI helper path. Runtime signals include DT validation failures for unsupported protocol/frame size/missing `ssel-active`, IRQ logs for RX overflow/TX underflow, and successful full-duplex, TX-only, and RX-only transfers.
