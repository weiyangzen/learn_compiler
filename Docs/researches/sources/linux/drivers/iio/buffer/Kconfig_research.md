# Research: sources/linux/drivers/iio/buffer/Kconfig

## Purpose
This Kconfig menu defines selectable generic Industrial I/O buffer implementations and helper layers: callback buffers, DMA buffers, DMAengine-backed buffers, hardware-consumer buffers, kfifo buffers, and triggered-buffer setup helpers.

## Important APIs/data structures
The relevant configuration symbols are `IIO_BUFFER_CB`, `IIO_BUFFER_DMA`, `IIO_BUFFER_DMAENGINE`, `IIO_BUFFER_HW_CONSUMER`, `IIO_KFIFO_BUF`, and `IIO_TRIGGERED_BUFFER`. `IIO_BUFFER_DMAENGINE` selects `IIO_BUFFER_DMA`; `IIO_TRIGGERED_BUFFER` selects `IIO_TRIGGER` and `IIO_KFIFO_BUF`.

## Control flow
There is no runtime control flow. Kconfig selection determines which buffer helper objects are built and whether dependent subsystems such as trigger support and kfifo buffering are pulled in automatically.

## Dependencies
The entries rely on the broader IIO core menu. Dependencies are mostly expressed as selects rather than explicit `depends on` clauses, because device drivers select these helpers when needed.

## Integration points
IIO device drivers choose these symbols to gain in-kernel push callbacks, DMA block queues, DMAengine integration, hardware-consumer attachment, software FIFO buffering, or triggered-buffer boilerplate.

## Risks
Missing `select` statements in client drivers can produce unresolved symbols or absent helper functionality. Over-selecting triggered-buffer support also enables kfifo and trigger infrastructure, increasing build surface.

## Test/build signals
Build signals are expected object inclusion under matching configs and correct automatic selection of `IIO_BUFFER_DMA` or `IIO_KFIFO_BUF` where required. Menu visibility should remain alphabetically organized as the comments request.
