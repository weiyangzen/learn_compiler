# Research: sources/linux/drivers/spi/spi-clps711x.c

## Purpose
Implements the CLPS711X/EP7209 synchronous serial SPI host. It drives a simple interrupt-paced byte transfer engine using a syscon bit for clock phase and GPIO descriptors for chip select.

## Important APIs/Data Structures
`struct spi_clps711x_data` holds the SYNCIO MMIO base, syscon regmap, SPI clock, transfer buffers, bits-per-word, and remaining length. Controller callbacks are `spi_clps711x_prepare_message()` and `spi_clps711x_transfer_one()`, with `spi_clps711x_isr()` completing each byte-paced transfer.

## Control Flow
Probe gets the IRQ, allocates a SPI host, configures GPIO CS, supported mode bits, and 1-8 bits-per-word, obtains the SPI clock and syscon phandle, maps SYNCIO, disables problematic extended mode, clears pending interrupt state, requests the IRQ, and registers the controller. Before each message, CPHA is reflected into `SYSCON3_ADCCKNSEN`. A transfer sets the clock rate, stores buffer pointers and length, writes the first frame with `SYNCIO_TXFRMEN`, then the ISR reads the received byte, stores it if requested, writes the next TX byte, or finalizes the transfer.

## Dependencies
Depends on platform devices, OF matching, clocks, IRQs, regmap/syscon, CLPS711X syscon definitions, GPIO descriptors, and MMIO accessors.

## Integration Points
Binds `cirrus,ep7209-spi`. It integrates with the SPI core through `transfer_one` returning `1`, indicating asynchronous completion by `spi_finalize_current_transfer()` in the ISR.

## Risks
The transfer path is byte-oriented and assumes the interrupt fires for every frame. There is no explicit timeout in this file, so lost interrupts can stall a transfer until the SPI core abort path intervenes. Clock phase is global through syscon and may affect other SYNCIO users if misconfigured. Extended mode is forcibly disabled due hardware problems.

## Test/Build Signals
Build with CLPS711X syscon headers, regmap, GPIO, clock, and SPI support. Runtime validation should cover CPHA and CS_HIGH modes, 1-8 bits-per-word transfers, RX-only/TX-only buffers, IRQ completion, and probe failure paths for missing syscon, clock, IRQ, or MMIO resource.
