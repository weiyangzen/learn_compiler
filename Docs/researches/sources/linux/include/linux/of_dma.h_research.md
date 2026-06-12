# Research: sources/linux/include/linux/of_dma.h

## Purpose
Defines Device Tree DMA controller/router registration and DMA channel lookup helpers.

## Important APIs/data structures
`struct of_dma` records controller list linkage, node, xlate callback, optional route allocator, router pointer, and private data. `struct of_dma_filter_info` carries DMA capability mask and filter callback. APIs register/free controllers and routers, devm-register controllers, request slave channels, and provide simple/channel-ID translators.

## Control flow
DMA controller drivers register an OF node with an xlate callback. Consumers request a named slave channel, the OF DMA core parses the phandle arguments, calls the translator or router allocator, and returns a `dma_chan` or error pointer. Devm registration adds automatic cleanup.

## Dependencies
Depends on `of.h`, DMA engine types, device-managed action helpers, and `CONFIG_DMA_OF`.

## Integration points
Integrates DT `dmas` properties with the DMAengine provider/consumer model and optional DMA routers.

## Risks
Translator callbacks must validate argument counts and channel IDs. Consumers must handle `ERR_PTR(-ENODEV)` in stub builds and NULL from simple translator failures.

## Test/build signals
Build signals are provider callback prototype matches. Runtime signals include successful channel lookup by name, cleanup on provider removal, and correct router allocation/free behavior.
