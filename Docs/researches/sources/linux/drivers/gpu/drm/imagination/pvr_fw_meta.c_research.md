# Research: sources/linux/drivers/gpu/drm/imagination/pvr_fw_meta.c

## Purpose
`pvr_fw_meta.c` implements the firmware processor operations for META-based PowerVR firmware. It configures the META wrapper, parses META LDR firmware streams, prepares bootloader arguments, maps firmware objects through the kernel VM, and handles META interrupts.

## Important APIs/data structures
The exported symbols are `pvr_meta_cr_read32()` and `pvr_fw_defs_meta`. Internal helpers process LDR commands (`LOADMEM`, `ZEROMEM`, `CONFIG`), configure META segment MMU entries and caches, compute firmware addresses, and map/unmap firmware objects. Important firmware structures come from `pvr_rogue_meta.h`, including LDR block headers and config blocks.

## Control flow
META initialization sizes the firmware heap to 32 MiB. Firmware processing starts with bootloader config entries, configures data-segment MMU, walks the LDR command stream to populate code/data/coremem allocations and boot register writes, configures caches, terminates the boot argument list, and adds optional coremem code information. Wrapper init programs master boot and Garten wrapper settings. Runtime IRQ methods check and clear the META slave-port IRQ status bit.

## Dependencies
The file depends on core firmware layout helpers, GEM-backed firmware objects, kernel VM mapping, Rogue CR definitions, META firmware definitions, feature values such as `meta_coremem_size`, and DRM logging for malformed firmware diagnostics.

## Integration points
`pvr_fw_init()` selects `pvr_fw_defs_meta` when `processor_type` is META. `pvr_fw_startstop.c` uses `pvr_meta_cr_read32()` during shutdown to detect debugger halt state. Firmware objects created by the core are mapped through `pvr_meta_vm_map()` into `kernel_vm_ctx` and translated through META-specific cached/uncached address bits.

## Risks
The LDR parser operates on firmware-provided offsets and must keep its bounds checks correct; malformed lengths or offsets can otherwise corrupt host-side firmware allocations. META address cacheability is encoded in address bits, so address helper changes can break coherency. The switch statement formatting around LDR command handling is unusual and should be treated carefully during edits. Coremem data zeroing is intentionally skipped because it cannot be directly zeroed through this path.

## Test/build signals
Build coverage should link `pvr_fw_defs_meta` and compile all Rogue META register macros. Runtime signals include successful LDR parsing, no "address not found in firmware segment" errors, bootloader argument termination, META wrapper register programming, and interrupt clear/pending behavior under FWCCB traffic.
