# Research: sources/linux/drivers/spi/spi-mpc512x-psc.c

## Purpose
`spi-mpc512x-psc.c` drives Freescale MPC512x Programmable Serial Controllers configured as SPI masters. It uses PSC FIFO slices, GPIO descriptors for chip select when present, and a completion signaled by TX FIFO empty interrupts.

## Important APIs/data structures
- `struct mpc512x_psc_spi` stores PSC/FIFO MMIO, type, IRQ, current bits-per-word, mclk rate, and TX interrupt completion.
- `struct mpc512x_psc_spi_cs` stores per-device speed and bits-per-word.
- Controller callbacks cover setup/cleanup, prepare/unprepare transfer hardware, and whole-message transfer.
- `mpc512x_psc_spi_transfer_rxtx()` is the main FIFO TX/RX engine.

## Control flow
Probe allocates a host, reads match data, sets mode bits and callbacks, maps PSC registers and adjacent FIFO registers, requests an IRQ, initializes completion, enables `mclk` and `ipg` clocks, configures PSC/FIFO hardware, and registers the controller. Message transfer iterates SPI transfers, applies transfer-specific speed/word size, activates CS on `cs_change`, writes FIFO chunks limited by TX and RX space, waits for TX-empty completion, drains RX data with bounded retries after TX completion, updates actual length, delays, and deactivates CS as needed. Hardware prepare enables PSC TX/RX; unprepare disables them and masks FIFO IRQs.

## Dependencies
The driver depends on PSC register definitions, platform/OF, clocks, GPIO descriptors, completions, IRQs, PowerPC I/O helpers, and SPI core. Source-visible module wiring uses `module_platform_driver(mpc512x_psc_spi_of_driver)` and `MODULE_DEVICE_TABLE(of, mpc512x_psc_spi_of_match)`.

## Integration points
OF compatibles are `fsl,mpc5121-psc-spi` and `fsl,mpc5125-psc-spi`. The host supports CPOL, CPHA, CS_HIGH, LSB_FIRST, GPIO descriptors, and per-transfer message handling.

## Risks
Clock divider calculation is simple and can under/overflow for invalid speeds. RX drain uses retry sleeps and can warn but still complete after short RX, so data integrity depends on FIFO behavior. FIFO size macros and adjacent register layout must match SoC hardware. Transfers with no TX and no RX are rejected.

## Test/build signals
Source-level build signals include the platform-driver declaration, OF table export, PSC helper references, and module metadata. Runtime validation includes OF probe, clock acquisition, IRQ completion, FIFO empty interrupt handling, CS GPIO behavior, and transfers spanning multiple FIFO chunks.
