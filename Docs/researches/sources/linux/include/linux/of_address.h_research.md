# Research: sources/linux/include/linux/of_address.h

## Purpose
Declares Device Tree address translation, resource conversion, I/O mapping, PCI range parsing, DMA range translation, and DMA coherency helpers.

## Important APIs/data structures
`struct of_pci_range_parser` tracks range parser state and cell widths; `struct of_pci_range` stores bus, CPU, parent, size, and flags. APIs include `of_translate_address`, `of_address_to_resource`, `of_iomap`, `of_io_request_and_map`, `of_get_address`, `of_get_pci_address`, range parser init/iteration, `of_pci_address_to_resource`, `of_range_to_resource`, and `of_dma_is_coherent`.

## Control flow
Callers read `reg`, `ranges`, or `dma-ranges`, initialize a parser, iterate entries, translate bus addresses to CPU resources, map I/O memory, or count address resources. Stubs return `-ENOSYS`, `-EINVAL`, NULL, or `OF_BAD_ADDR` when support is disabled.

## Dependencies
Depends on `of.h`, `ioport.h`, `io.h`, errno, endian cells, and `CONFIG_OF_ADDRESS` / `CONFIG_OF` gates.

## Integration points
Integrates DT nodes with platform resources, PCI host bridge windows, DMA masks/coherency, and MMIO mapping paths.

## Risks
Cell-width mismatches and range parser state reuse can produce wrong resource sizes or addresses. I/O mappings must observe resource ownership and error-pointer returns from request-and-map.

## Test/build signals
Build signals are conditional-stub coverage. Runtime signals include correct `/proc/iomem` resources, successful `of_iomap`, valid PCI BAR resources, and DMA coherency matching DT properties.
