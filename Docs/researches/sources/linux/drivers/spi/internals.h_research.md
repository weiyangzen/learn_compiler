# Research: sources/linux/drivers/spi/internals.h

## Purpose
This private SPI header declares helpers shared by SPI core implementation files, especially queue flushing and DMA buffer mapping support. Its comment explicitly limits use to `spi-mem.c` and `spi.c`.

## Important APIs/Data Structures
- `spi_flush_queue(struct spi_controller *ctrl)` is declared for queue cleanup/control.
- `spi_map_buf()` and `spi_unmap_buf()` map linear buffers into `sg_table` structures when `CONFIG_HAS_DMA` is enabled.
- Stubbed non-DMA versions return `-EINVAL` or no-op.
- `spi_xfer_is_dma_mapped()` checks whether a transfer is DMA-capable and has mapped TX or RX scatterlists.

## Control Flow
The only inline behavior is conditional: when DMA is unavailable, map attempts fail and unmap does nothing. `spi_xfer_is_dma_mapped()` calls the controller `can_dma` hook and then checks transfer scatterlist mapping flags.

## Dependencies
It depends on `linux/device.h`, `linux/dma-direction.h`, `linux/scatterlist.h`, and `linux/spi/spi.h`. The DMA helper declarations depend on `CONFIG_HAS_DMA`.

## Integration Points
This header is an internal contract between SPI core and SPI memory implementation files. Controller drivers indirectly rely on this behavior through framework mapping decisions, but should not include the header directly.

## Risks
Because this is a private header, widening its use outside SPI core would expose unstable internals. The helper `spi_xfer_is_dma_mapped()` requires `can_dma` to be non-null and truthful; a controller that reports DMA capability without mapped SG state will not be treated as DMA mapped.

## Test/Build Signals
Builds with and without `CONFIG_HAS_DMA` should both compile. Non-DMA builds provide explicit stubs, so callers must handle `-EINVAL`. Static analysis should confirm only SPI core files include this private header.
