# Research: sources/linux/drivers/nvmem/layouts/Kconfig

## Purpose
This Kconfig file defines the NVMEM layout subsystem symbol and selectable layout parser modules.

## Important APIs/data structures
`NVMEM_LAYOUTS` is a boolean depending on OF. Within the layout menu, `NVMEM_LAYOUT_SL28_VPD`, `NVMEM_LAYOUT_ONIE_TLV`, and `NVMEM_LAYOUT_U_BOOT_ENV` define optional parsers and select checksum/network helper libraries as needed.

## Control flow
The top-level NVMEM Kconfig implies `NVMEM_LAYOUTS`, then sources this file. If layouts are enabled, the "Layout Types" menu exposes individual tristate layout drivers. Selected symbols drive object inclusion in `layouts/Makefile`.

## Dependencies
The layout subsystem depends on OF. SL28 VPD selects `CRC8`, ONIE TLV selects `CRC32`, and U-Boot environment selects `CRC32` plus `GENERIC_NET_UTILS`.

## Integration points
Symbols here enable parser modules that register on the `nvmem-layout` bus implemented by `layouts.c`. Provider DT nodes use an `nvmem-layout` child with compatible strings matched by these parser drivers.

## Risks
Missing helper selections cause link failures. Enabling layout parsers without OF is prevented by the parent dependency. New layout drivers must be added here and to the layouts Makefile together.

## Test/build signals
Build signals include menu visibility only when OF layouts are available, successful module builds for each selected layout, and correct helper library selection for checksum-dependent parsers.
