# Research: sources/linux/drivers/spi/spi-img-spfi.c

## Purpose
Imagination Technologies SPFI SPI controller driver. It supports PIO and DMA transfers, dual/optional quad modes, runtime PM, and message-level hardware configuration.

## Important APIs/Data Structures
- `struct img_spfi` stores device/controller pointers, MMIO base/physical address, IRQ, two clocks, optional RX/TX DMA channels, DMA busy flags, and a spinlock.
- Register definitions cover per-device timing, control, transaction size, port state, FIFO data windows, and interrupt status/enable/clear.
- SPI hooks: `prepare_message`, `unprepare_message`, `transfer_one`, `can_dma`, and `handle_err`.
- DMA callbacks finalize transfers only after both directions have completed.

## Control Flow
- `img_spfi_probe()` allocates a host, maps MMIO, requests IRQ, gets and enables clocks, resets hardware, configures controller capabilities, optionally obtains DMA channels, enables runtime PM, and registers the controller.
- `img_spfi_prepare()` programs chip select, CPOL, and CPHA in `SPFI_PORT_STATE`.
- `img_spfi_config()` computes clock divider, programs transaction size, enables TX/RX DMA control bits, selects single/dual/quad transfer mode, and enables the serial engine.
- `img_spfi_transfer_one()` rejects lengths beyond 16-bit transaction size, configures hardware, and chooses DMA if available and length exceeds FIFO size, otherwise PIO.
- PIO loops push and pull 32-bit or 8-bit FIFO windows until all bytes are processed, then waits for ALLDONE.
- DMA prepares slave SG descriptors, starts RX before TX, starts hardware, and finalizes from callbacks.

## Dependencies
- Depends on OF platform probing, SPI core, runtime/system PM, clock framework, DMA engine, scatterlists, IRQ handling, and MMIO.
- Device tree can provide `img,supports-quad-mode` and `spfi-max-frequency`.

## Integration Points
- Registers platform driver `img-spfi` with compatible `img,spfi`.
- Exposes CPOL/CPHA, dual TX/RX, optional quad TX/RX, 8/32 bits per word, GPIO descriptors, and min/max speeds derived from SPFI clock.
- Uses SPI core DMA mapping by assigning `host->dma_tx`, `host->dma_rx`, and `host->can_dma`.

## Risks
- PIO pointer arithmetic is performed on `void *`-style buffers; kernel compiler assumptions make this work, but it is a fragile idiom.
- DMA callbacks each call `spfi_wait_all_done()`, so full-duplex DMA can wait for transaction completion twice.
- Error handler terminates DMA and clears busy flags but does not explicitly reset hardware; reset occurs during unprepare.
- Length limit is 65535 bytes per transfer because transaction size is 16 bits.
- Quad support depends entirely on a DT property.

## Test/Build Signals
- Build requires SPI, OF, clock framework, PM, and optional DMA engine.
- Probe tests should cover clock enable failures, DMA deferral/fallback, max-frequency property handling, and IRQ request.
- Runtime tests should cover PIO short transfers, DMA long transfers, TX-only/RX-only/full-duplex, dual/quad mode, timeout reset, runtime suspend/resume, and system suspend/resume.
