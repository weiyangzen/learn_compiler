# Research: sources/linux/drivers/spi/spi-sifive.c

## Purpose
Implements a host-mode SPI controller driver for SiFive SPI hardware. It configures chip-select polarity, SPI clock mode, FIFO watermarks, and frame format, then moves byte-oriented transfers through the controller FIFOs with either polling or interrupt/completion waits.

## Important APIs/data structures
The central private state is `struct sifive_spi`, containing the MMIO base, bus clock, FIFO depth, cached inactive chip-select mask, and a completion used by the IRQ path. SPI core hooks are `sifive_spi_prepare_message()`, `sifive_spi_set_cs()`, and `sifive_spi_transfer_one()`. Register helpers `sifive_spi_read()` and `sifive_spi_write()` wrap `ioread32()` and `iowrite32()`. Probe uses `spi_alloc_host()`, `devm_platform_ioremap_resource()`, `devm_clk_get_enabled()`, `devm_request_irq()`, and `spi_register_controller()`.

## Control flow
Probe maps registers, enables the bus clock, requests the IRQ, reads optional device-tree FIFO and bits-per-word properties, probes the number of chip-select lines by writing `CSDEF`, initializes hardware defaults, and registers the SPI controller. Per message, `prepare_message` selects chip select, updates inactive polarity, and writes clock phase/polarity. Per transfer, `sifive_spi_prep_transfer()` programs `SCKDIV` and `FMT`, chooses single/dual/quad protocol, sets LSB-first and transmit-only direction bits, and returns whether polling is cheaper than interrupt sleep. `sifive_spi_transfer_one()` chunks by FIFO depth, writes transmit bytes, waits for RX or TX watermark, and drains RX data when needed. The IRQ handler clears future interrupt use by disabling `IE` and completes the pending transfer wait.

## Dependencies
Depends on Linux SPI controller APIs, platform-device probing, device-tree properties, common clock APIs, MMIO accessors, completions, interrupt handling, and `log2` helpers for chip-select probing. It only advertises 8-bit words despite reading a SiFive maximum bits-per-word property.

## Integration points
The driver binds to `sifive,spi0`, registers as `sifive_spi`, and exposes SPI modes `CPHA`, `CPOL`, `CS_HIGH`, `LSB_FIRST`, plus dual/quad TX/RX. Runtime integration is through the generic SPI message pump and platform PM: suspend unregisters active transfers via `spi_controller_suspend()`, disables interrupts, and gates the clock; resume re-enables the clock and resumes the controller.

## Risks
The transfer path assumes a transmit buffer because the controller is registered with `SPI_CONTROLLER_MUST_TX`; callers relying on implicit dummy TX depend on SPI core handling. Only 8-bit words are actually supported, and the format length write uses the transfer bits-per-word directly, so future widening would require buffer packing changes. Clock divisor calculation masks to 12 bits and does not reject unachievable low speeds. The interrupt wait has no timeout, so lost watermark interrupts could hang a transfer.

## Test/build signals
Build coverage comes from compiling the platform driver with SPI, OF, clock, IRQ, and PM support. Runtime signals include successful probe logs with mapped IRQ and chip-select count, SPI loopback or flash transactions at mode 0-3, dual/quad transfer tests, suspend/resume with clocks restored, and timeout-free operation in both polling and interrupt-selected transfer sizes.
