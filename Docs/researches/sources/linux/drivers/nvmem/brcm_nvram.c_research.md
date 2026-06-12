# Research: sources/linux/drivers/nvmem/brcm_nvram.c

## Purpose
This file exposes Broadcom memory-mapped NVRAM as an NVMEM provider and dynamically creates NVMEM cells for NVRAM key/value variables.

## Important APIs/data structures
`struct brcm_nvram` stores the copied NVRAM buffer, detected length, padding byte, and generated `nvmem_cell_info` array. `struct brcm_nvram_header` models the FLSH header. `brcm_nvram_read()` serves reads from the copied buffer and fills beyond data length with the padding byte. MAC-address variables use `brcm_nvram_read_post_process_macaddr()`.

## Control flow
Probe copies the mapped NVRAM resource into RAM after trimming trailing padding, initializes legacy bcm47xx NVRAM access from the MMIO region, parses the header, builds one cell per `name=value` variable after the header, and registers the NVMEM provider. MAC variables `et0macaddr`, `et1macaddr`, and `et2macaddr` are exposed as binary Ethernet addresses with optional index increments.

## Dependencies
The driver depends on MMIO, Broadcom bcm47xx NVRAM helper initialization, Ethernet address parsing helpers, OF matching, and the NVMEM provider/consumer types.

## Integration points
It binds to `brcm,nvram`. It registers early with `subsys_initcall_sync()` so other platform code can consume NVRAM-derived cells. Device-tree child nodes matching variable names can be attached to generated cells.

## Risks
Parsing mutates the copied buffer temporarily to split `name=value` strings and must restore the byte. Malformed variables without `=` stop cell creation. Very large detected data sizes warn but still allocate/copy. The driver trusts the header length after checking it does not exceed the mapped size.

## Test/build signals
Build signals require `CONFIG_NVMEM_BRCM_NVRAM` and selected `GENERIC_NET_UTILS`. Runtime signals include valid `FLSH` header detection, generated NVMEM cells for variables, correct padding on reads beyond data length, and MAC post-processing returning six-byte addresses.
