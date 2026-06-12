# Research: sources/linux/drivers/spi/spi-davinci.c

## Purpose
Implements the Texas Instruments DaVinci/DA8xx/Keystone SPI master using the legacy `spi_bitbang` framework. It supports interrupt, polling, and DMA transfer paths plus platform/DT configuration for timing, parity, handshaking, and chip-select behavior.

## Important APIs/Data Structures
`struct davinci_spi` stores the bitbang controller, clock, MMIO base, IRQ, completion, TX/RX cursors, DMA channels, platform data, per-CS bytes-per-word, and function pointers for 8- or 16-bit buffer access. Local platform config types are `struct davinci_spi_platform_data`, `struct davinci_spi_config`, and OF match data. Key callbacks include `davinci_spi_setup()`, `davinci_spi_setup_transfer()`, `davinci_spi_bufs()`, `davinci_spi_irq()`, and `davinci_spi_can_dma()`.

## Control Flow
Probe obtains platform data or DT-derived variant data, allocates per-CS state, maps registers, requests a threaded IRQ, enables the clock, sets bitbang callbacks, optionally requests DMA channels, resets and initializes the controller, then starts `spi_bitbang`. Device setup configures internal/GPIO CS, READY, loopback, and per-device DT `ti,spi-wdelay`. Transfer setup programs `SPIFMT0`, prescaler, data width, CPOL/CPHA, parity, wait-enable, and delay registers. Data transfer initializes counts, enables the SPI block, starts either PIO/IRQ, polling, or DMA, waits for completion/timeout, checks error flags, and powers the module down.

## Dependencies
Depends on platform devices, OF, clocks, GPIO descriptors, DMA engine, EDMA platform data types, completions, threaded IRQs, `spi_bitbang`, and MMIO helpers.

## Integration Points
Binds `ti,dm6441-spi`, `ti,da830-spi`, and `ti,keystone-spi`, or legacy platform data. SPI devices can provide `ti,spi-wdelay`; DMA channels are named `rx` and `tx`.

## Risks
The file has several hardware-version branches and mode quirks, including READY support only on version 2. DMA is rejected for vmalloc buffers and short transfers. Timeout math depends on speed and length and can misrepresent unusual bus rates. The bitbang stack and manual CS handling make CS_WORD/GPIO/internal CS interactions sensitive.

## Test/Build Signals
Build with TI platform SPI, `spi_bitbang`, DMA engine, OF, clocks, and GPIO support. Runtime checks should cover PIO, interrupt, and DMA paths, 2-16 bits-per-word, internal and GPIO CS, SPI_READY, loopback, error flag reporting, DT and platform-data setup, and removal releasing DMA channels.
