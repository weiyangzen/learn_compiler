# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_mips.h

## Purpose
This header defines the firmware-side MIPS memory layout, page-table formats, remap regions, debug state layout, and helper macros used by the PowerVR Rogue firmware processor support code. It is the contract between host driver code and MIPS firmware-visible boot/debug structures.

## Important APIs/Data Structures
- Page constants: `ROGUE_MIPSFW_LOG2_PAGE_SIZE_*`, page masks, and page-table sizing macros.
- EntryLo/PTE fields: PFN masks, cache-policy bits, valid/dirty/global flags, and inhibit bits.
- Remap/trampoline definitions for boot, data, code, permanent mappings, stack, registers, and sensitive physical-address handling.
- `struct rogue_mipsfw_boot_data`: stack, register base, page-table DMA addresses, and page-table sizing passed to firmware boot.
- `struct rogue_mips_tlb_entry`, `struct rogue_mips_remap_entry`, and `struct rogue_mips_state`: exported debug/error dump layouts.

## Control Flow
There is no executable control flow in this header. Runtime users consume the constants to build firmware boot records, populate MIPS page tables, configure remap windows, and decode MIPS error dumps. The file includes `pvr_rogue_mips_check.h` at the end so layout checks compile after all structs are declared.

## Dependencies
- Linux `bits.h` and `types.h` for bit helpers and fixed-width integer types.
- `pvr_rogue_mips_check.h` for compile-time ABI validation.
- Consumers such as `pvr_vm_mips.c` and MIPS firmware setup code rely on these constants.

## Integration Points
- `pvr_vm_mips.c` uses page size, page-table size, cache policy, PFN mask, and PTE flag definitions to allocate and populate firmware page tables.
- Firmware boot code expects `rogue_mipsfw_boot_data` at documented offsets.
- Debug and fault-dump paths can decode `rogue_mips_state`, TLB entries, remap entries, C0 cause/debug fields, and NMI shared data.

## Risks
- The header encodes firmware ABI and hardware register assumptions; changing field offsets, masks, or sizes can break firmware boot or debug decoding.
- Physical bus width affects PFN masks and cache policy, so incorrect feature reporting can produce invalid PTEs.
- Remap/trampoline definitions protect sensitive address ranges; mistakes can expose the firmware to wrapper remap aliasing bugs.

## Test/Build Signals
- Layout is guarded by static assertions in `pvr_rogue_mips_check.h`.
- Build coverage comes from any configuration compiling Rogue MIPS firmware support.
- Runtime validation is indirect through firmware boot, MMU mappings, and debug dump correctness.
