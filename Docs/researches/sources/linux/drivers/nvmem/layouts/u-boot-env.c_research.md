# Research: sources/linux/drivers/nvmem/layouts/u-boot-env.c

## Purpose
Implements the reusable NVMEM layout parser for U-Boot environment images. It validates image CRCs, parses NUL-separated `name=value` variables, creates dynamic NVMEM cells for each variable, and registers an NVMEM layout driver for standard, redundant, and Broadcom formats.

## Important APIs/data structures
`u_boot_env_parse()` is exported for other providers. Internal image structs describe single, redundant, and Broadcom headers. `u_boot_env_parse_cells()` emits `struct nvmem_cell_info` entries, and the `ethaddr` post-processor converts textual MAC addresses into binary `ETH_ALEN` values with optional indexed incrementing.

## Control flow
The parser chooses the environment size from `env-size` or `nvmem_dev_size()`, reads the full NVMEM image, selects offsets by `enum u_boot_env_format`, verifies CRC32 over the format-specific data region, terminates the buffer, then walks `name=value` strings until an invalid or empty entry. Layout probe installs `add_cells` and registers with the NVMEM layout core.

## Dependencies
Depends on the NVMEM provider and layout APIs, OF match data, CRC32 helpers, Ethernet address helpers, device properties, and dynamic memory allocation.

## Integration points
Used both as a native NVMEM layout driver and by the MTD-backed U-Boot environment provider in `sources/linux/drivers/nvmem/u-boot-env.c` through the exported parser. Child DT nodes can attach metadata to generated cells by matching variable names.

## Risks
A bad CRC rejects the entire environment. The parser mutates the read buffer while splitting keys from values, so callers must pass private writable storage. Cell creation ignores `nvmem_add_one_cell()` errors, making partial registration possible. `ethaddr` cells require exact string length and valid MAC text.

## Test/build signals
Build coverage comes from `CONFIG_NVMEM_LAYOUT_U_BOOT_ENV` style layout selection and module registration. Runtime signals are `Invalid calculated CRC32`, `Device too small for u-boot-env`, and NVMEM cell visibility for parsed variables.
