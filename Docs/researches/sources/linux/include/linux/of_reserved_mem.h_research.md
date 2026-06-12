# Research: sources/linux/include/linux/of_reserved_mem.h

## Purpose
Declares reserved-memory descriptors, match declaration macros, and helpers that attach reserved memory regions to devices.

## Important APIs/data structures
`struct reserved_mem` stores name, fdt node, physical base, size, ops, and private data. `struct reserved_mem_ops` provides `device_init` and `device_release`. APIs look up regions, attach by index/name, convert regions to resources, count regions, release attachments, and declare handlers with `RESERVEDMEM_OF_DECLARE`.

## Control flow
Early reserved-memory parsing creates `reserved_mem` entries and binds compatible-specific ops. Device probe code attaches a region referenced by `memory-region`, calls region-specific init, and releases it during device teardown.

## Dependencies
Depends on OF, resources, physical addresses, initcall/of table macros, and `CONFIG_OF_RESERVED_MEM`.

## Integration points
Integrates DT `reserved-memory` nodes with DMA pools, framebuffer/carveout users, remoteproc, CMA-like regions, and device-specific memory ownership.

## Risks
Physical ranges must not overlap incorrectly and must match actual reserved boot memory. Device init/release callbacks need symmetric lifetime handling, especially for shared regions.

## Test/build signals
Build signals are reserved-memory handlers collected in the OF table. Runtime signals include reserved ranges in boot logs, successful device attachment by name/index, and correct resource base/size.
