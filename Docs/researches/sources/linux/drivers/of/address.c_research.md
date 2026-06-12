# Research: sources/linux/drivers/of/address.c

## Purpose
Implements Device Tree address, range, DMA range, PCI/ISA/default bus translation, resource conversion, and OF I/O mapping helpers.

## Important APIs/data structures
Important exported APIs include `of_translate_address()`, `of_translate_dma_address()`, `of_translate_dma_region()`, `__of_get_address()`, `of_property_read_reg()`, PCI range parser/init helpers, `of_dma_get_range()`, `of_dma_is_coherent()`, `of_address_to_resource()`, `of_pci_address_to_resource()`, `of_iomap()`, and `of_io_request_and_map()`.

## Control flow
The core translator selects an `of_bus` implementation for the parent, copies address cells, then walks up parents applying `ranges` or `dma-ranges` through bus-specific map/translate callbacks until root or failure. Resource helpers fetch `reg` or `assigned-addresses`, translate to CPU or PIO address, apply nonposted MMIO flags, and fill `struct resource`. DMA helpers parse the first usable `dma-ranges`, merge contiguous PCI ranges, and report coherence properties.

## Dependencies
Depends on OF core property/node helpers, PCI and logic PIO helpers, resource overflow checks, I/O remapping, DMA direct coherence defaults, KUnit visibility, and optional `CONFIG_PCI`/`CONFIG_HAS_DMA` paths.

## Integration points
Used by platform and PCI drivers through OF resource APIs, by DMA setup code for bus DMA regions/coherency, and by `of_iomap()` consumers that map DT-described MMIO resources.

## Risks
Translation behavior depends on correct `#address-cells`, `#size-cells`, `ranges`, and `dma-ranges`. Empty or absent ranges have special quirks for PowerPC/Apple and DMA walking. Overflow is guarded, but bad DT can still yield `OF_BAD_ADDR` or invalid resources. PIO translation can fail if host ranges are not registered early enough.

## Test/build signals
KUnit can target `__of_address_resource_bounds()`. Runtime debug output is gated by debug logging. Exported helper failures commonly return `-EINVAL`, `-ENOENT`, `-ENODEV`, `-EOVERFLOW`, or `OF_BAD_ADDR`.
