# Research: sources/linux/drivers/soc/apple/sart.c

## Purpose
Implements the Apple SART DMA address filter driver. It lets client drivers add and remove physical memory regions that coprocessors are allowed to access.

## Important APIs/data structures
Exports `devm_apple_sart_get()`, `apple_sart_add_allowed_region()`, and `apple_sart_remove_allowed_region()`. `struct apple_sart_ops` abstracts v0/v2/v3 register layouts. `struct apple_sart` tracks MMIO registers, variant ops, bootloader-protected entries, and dynamically used entries.

## Control flow
Probe maps registers, selects variant ops from OF match data, scans all 16 entries, and marks non-empty bootloader entries as protected. Clients get the SART through an `apple,sart` phandle. Adding a region skips protected and used entries, validates alignment/size, writes allow flags and shifted address/size fields, and records use. Removing searches non-protected entries by exact address/size, clears the hardware entry, and clears the used bit. Shutdown clears non-protected entries.

## Dependencies
Depends on platform/OF APIs, MMIO accessors, bitfields, public `linux/soc/apple/sart.h`, device links, and Apple DT compatibles.

## Integration points
Used by Apple coprocessor client drivers that need DMA windows without a full IOMMU. Binds to `apple,t6000-sart`, `apple,t8103-sart`, and `apple,t8015-sart`.

## Risks
There is no mutex around `used_entries`; concurrent add/remove callers could race. Region removal requires an exact physical address and size match. `sart_set_entry()` shifts `paddr` by `size_shift` and `size` by `paddr_shift`; this matches equal shifts in current variants but is fragile if future hardware differs.

## Test/build signals
Build requires `CONFIG_APPLE_SART`. Runtime validation includes bootloader entry preservation, successful add/remove of aligned regions, rejection of misaligned or oversized regions, and DMA success from a SART-protected coprocessor.
