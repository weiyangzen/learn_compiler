# Research: sources/linux/drivers/iio/adc/ad7606_spi.c

## Purpose
`ad7606_spi.c` is the SPI frontend for the AD7606 family core. It supplies SPI block reads, register access for software-mode devices, command encoding differences between AD7616 and AD7606B/C, optional SPI offload streaming, scan-mask validation, and SPI/OF device matching.

## Important APIs and Data Structures
`struct spi_bus_data` stores offload handles, trigger handle, transfer, and message. Bus operation tables include `ad7606_spi_bops`, `ad7607_spi_bops`, `ad7608_spi_bops`, `ad7616_spi_bops`, `ad7606b_spi_bops`, and `ad7606c_18_spi_bops`.

Block readers handle standard 16-bit big-endian reads, 14-bit transfers into 16-bit storage for AD7607, and 18-bit transfers into 32-bit storage for AD7608/AD7606C-18. Register helpers use the common state's `d16` buffer and `rd_wr_cmd()` callback. Offload setup uses SPI offload provider/consumer APIs and an IIO DMAengine buffer.

## Control Flow
`ad7606_spi_probe()` resolves `struct ad7606_bus_info` from match data and calls `ad7606_probe()` with the SPI IRQ and selected bus ops. During normal reads, the core invokes `read_block()`. In software mode, the core invokes `reg_read()`, `reg_write()`, and `sw_mode_config()`.

If SPI offload is available, `ad7606_spi_offload_probe()` registers a data-ready trigger, obtains RX DMA, installs offload buffer setup ops, and marks `st->offload_en`. Buffer enable prepares an RX stream transfer sized from the active scan type and channel count, optimizes the message, enables the offload trigger, and starts the conversion PWM swing. Buffer disable stops PWM, disables the trigger, and unoptimizes the SPI message.

## Dependencies
The file depends on SPI core, SPI offload, DMAengine-backed IIO buffers, bitmap helpers, PWM helpers exported by the core, and AD7606 dt binding trigger-event constants.

## Integration Points
It consumes chip-info symbols exported by `ad7606.c` and imports namespaces `IIO_AD7606` and `IIO_DMAENGINE_BUFFER`. The offload trigger matches `AD7606_TRIGGER_EVENT_BUSY`. `update_scan_mode()` enforces all ADC channels enabled when offload is active because the DMA stream cannot demultiplex skipped simultaneous samples.

## Risks
Transfer width and buffer storage must match the chip's real bit width. Register command encoding differs by chip family, so assigning the wrong bus ops will corrupt software-mode accesses. Offload mode rejects partial scan masks and depends on PWM conversion control being available and correctly configured by the core.

## Test and Build Signals
Build should cover SPI, SPI offload, DMAengine IIO buffers, and namespace imports. Runtime tests should include standard SPI readout, 14-bit and 18-bit variants, software-mode register writes, offload buffer enable/disable, and partial scan-mask rejection in offload mode.
