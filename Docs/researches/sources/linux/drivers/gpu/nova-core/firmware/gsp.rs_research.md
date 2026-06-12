# Research: sources/linux/drivers/gpu/nova-core/firmware/gsp.rs

## Purpose
This file loads GSP firmware and prepares the radix-3 page tables and signatures expected by the GSP bootloader.

## Important APIs and Data Structures
`GspFirmware` owns DMA-mapped firmware bytes (`fw`), level-2 and level-1 SG-backed page tables, a coherent level-0 page table, firmware size, coherent signature bytes, and the RISC-V bootloader firmware. `radix3_dma_handle()` returns the level-0 DMA address. `map_into_lvl()` serializes DMA addresses from an SG table into a page-table vector.

## Control Flow
`GspFirmware::new()` requests the `gsp` firmware, extracts the `.fwimage` ELF section, maps it through an SG table, builds level-2 entries pointing to firmware pages, builds level-1 entries pointing to level-2 pages, writes level-0 entry pointing to level-1, selects the signature ELF section by architecture/chipset, maps signatures coherently, requests `bootloader`, and parses it as `RiscvFirmware`.

## Dependencies
The module depends on common firmware request and ELF helpers, SG table DMA mapping, coherent allocations, chipset/architecture metadata, RISC-V firmware parsing, GSP page size, and numeric conversion helpers.

## Integration Points
`gsp/boot.rs` creates `GspFirmware` before computing `FbLayout`. `fb.rs` uses its size and bootloader size to reserve framebuffer ranges. `gsp/fw.rs` uses its DMA handles and signature metadata to build `GspFwWprMeta`.

## Risks
ELF section names are firmware-version contracts. Page table generation assumes 4 KiB GSP pages and that SG entries can be represented by page-granular DMA addresses. The level-0 table only stores the first level-1 page address; if future layouts require multiple level-1 roots, this code would need changes.

## Test/Build Signals
Signals include successful extraction of `.fwimage` and the correct `.fwsignature_*` section, valid SG mapping, nonzero radix3 level-0 DMA handle, parsed bootloader app version, and successful Booter consumption of WPR metadata.
