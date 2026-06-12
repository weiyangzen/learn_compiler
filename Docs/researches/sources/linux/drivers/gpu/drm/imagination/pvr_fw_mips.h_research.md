# Research: sources/linux/drivers/gpu/drm/imagination/pvr_fw_mips.h

## Purpose
`pvr_fw_mips.h` defines the private data needed by the MIPS firmware processor implementation and related MIPS VM code.

## Important APIs/data structures
The key definition is `struct pvr_fw_mips_data`, containing firmware page-table pages, CPU mapping pointer, DMA mappings, boot-code/data/exception DMA addresses, cache policy, and PFN mask. `PVR_MIPS_PT_PAGE_COUNT` derives the number of host pages needed for the firmware's fixed 4 KiB page-table area.

## Control flow
MIPS VM initialization allocates and maps the page-table resources described here. Firmware processing fills boot DMA fields and boot-data page-table physical addresses. Wrapper init consumes the DMA fields to program remap registers, while MIPS VM map/unmap routines use page table metadata to map firmware objects.

## Dependencies
The header depends on `pvr_rogue_mips.h`, Linux page sizing, math helpers, and DMA address types. It forward-declares GEM object types used elsewhere in the MIPS VM path.

## Integration points
`pvr_fw_device.processor_data.mips_data` points at this structure. `pvr_fw_mips.c` and `pvr_vm_mips` share it to coordinate boot remapping and firmware heap mappings.

## Risks
The table sizing assumes the firmware page-table constants remain consistent with MIPS firmware expectations. DMA address arrays are indexed by host pages while boot data exposes 4 KiB firmware page addresses, making off-by-one or offset mistakes easy during maintenance.

## Test/build signals
Build coverage should catch changes to Rogue MIPS constants or page macros. Runtime signals include successful MIPS VM init/fini, valid DMA-mapped page table entries in boot data, and no out-of-range page table accesses during firmware object mapping.
