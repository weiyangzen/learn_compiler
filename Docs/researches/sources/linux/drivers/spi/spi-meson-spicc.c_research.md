# Research: sources/linux/drivers/spi/spi-meson-spicc.c

## Purpose
`spi-meson-spicc.c` implements the Amlogic Meson SPICC SPI communication controller host driver. It supports FIFO-driven PIO transfers, a special 64-bit DMA path, SoC-specific clocking, pin idle handling, loopback, and GPIO descriptors.

## Important APIs/data structures
- `struct meson_spicc_data` captures SoC capabilities: speed limits, FIFO size, output-enable support, enhanced clock divider, and peripheral clock requirement.
- `struct meson_spicc_device` stores controller state, clocks, completion, current transfer buffers/counters, pinctrl states, DMA addresses, and feature data.
- Controller callbacks include setup/cleanup, prepare message, unprepare transfer hardware, and transfer-one.
- Clock helpers register synthetic divider clocks for power-of-two and enhanced clock modes.

## Control flow
Probe allocates a host, reads match data, maps registers, disables IRQs, requests the IRQ, enables core and optional pclk clocks, obtains pinctrl, resets hardware, configures controller capabilities, enables output pins or idle pin states, registers divider clocks, and registers the SPI controller. Message preparation programs master mode, CPOL/CPHA, CS polarity/number, ready handling, default 8-bit word, no wait cycles, and loopback. Each transfer sets buffers and counters, computes bytes per word, sets clock rate and IO delay, resets FIFOs, then either starts DMA for 64-bit transfers of at least 16 bytes or PIO bursts. IRQs drain RX, set up the next burst, or complete the transfer. Unprepare disables IRQs, resets the device, and restores default pinctrl for older variants.

## Dependencies
The driver depends on platform/OF, clocks and clock providers, resets, pinctrl, DMA mapping, completions, IRQs, MMIO, and SPI core. Source-visible module wiring uses `module_platform_driver(meson_spicc_driver)` and `MODULE_DEVICE_TABLE(of, meson_spicc_of_match)`.

## Integration points
OF compatibles are `amlogic,meson-gx-spicc`, `amlogic,meson-axg-spicc`, and `amlogic,meson-g12a-spicc`. It exposes four chip selects, GPIO descriptors, `SPI_CPHA`, `SPI_CPOL`, `SPI_CS_HIGH`, `SPI_LOOP`, mandatory TX/RX flags, and SoC-specific speed limits.

## Risks
The DMA path is tied to 64-bit words and requires both TX/RX buffers; other widths use PIO. Timeout computation depends on transfer length and speed with fixed tolerance. Older SoCs without hardware output-enable rely on optional pinctrl idle states. FIFO and DMA burst programming is complex and must preserve CS timing across chunks.

## Test/build signals
Source-level build signals include the platform-driver declaration, OF table export, clock-provider helper usage, and module metadata. Runtime signals include probe success per compatible, clock registration failures, IRQ completion, timeout returns, and loopback mode operation. Exercise 8/16/24/32-bit PIO and 64-bit DMA-sized transfers to cover both paths.
