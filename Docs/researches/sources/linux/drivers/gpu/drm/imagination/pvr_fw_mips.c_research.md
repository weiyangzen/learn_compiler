# Research: sources/linux/drivers/gpu/drm/imagination/pvr_fw_mips.c

## Purpose
`pvr_fw_mips.c` implements processor operations for MIPS-based firmware. It initializes the MIPS firmware VM, processes ELF firmware, fills MIPS boot data, programs wrapper remaps, translates firmware addresses, and handles wrapper interrupts.

## Important APIs/data structures
The main exported object is `pvr_fw_defs_mips`. The file uses `struct pvr_fw_mips_data` to track MIPS page tables and DMA addresses, `rogue_mipsfw_boot_data` for bootloader data, and firmware layout entries for boot code, boot data, exception code, and stack.

## Control flow
MIPS init configures a 16 MiB firmware heap with a 1 MiB reserved region and initializes MIPS VM state. Firmware processing loads ELF segments through `pvr_fw_process_elf_command_stream()`, locates required boot sections, records DMA addresses for remap registers, and writes stack, register-base, and page-table metadata into the boot-data structure. Wrapper init validates physical bus width, configures boot ISA mode, sets remap windows for boot code/data/exceptions, applies BRN63553 workaround when needed, sets Garten wrapper idle control, and enables debug access.

## Dependencies
This file depends on `pvr_vm_mips` for page-table setup and mapping ops, `pvr_gem` for DMA address lookup, `pvr_fw_util.c` for ELF loading, `pvr_rogue_mips.h` for boot layout constants, feature queries such as `phys_bus_width`, and Rogue CR definitions.

## Integration points
Core firmware initialization selects this operation table for MIPS devices. The core firmware object mapper delegates to `pvr_vm_mips_map()` and `pvr_vm_mips_unmap()`. MIPS-specific processor data is stored in `pvr_dev->fw_dev.processor_data.mips_data` and must be created/freed by `pvr_vm_mips_init/fini`.

## Risks
The implementation assumes required firmware layout entries exist and that the firmware object DMA offsets are valid. Physical bus width must exceed 32 bits; unsupported hardware fails wrapper init. Page-table address translation accounts for host page sizes larger than the firmware's 4 KiB page size, so changes around `PAGE_SHIFT` or table sizing are sensitive. Fixed data address mode is enabled for MIPS and must match firmware layout.

## Test/build signals
Build signals include availability of MIPS VM helpers and Rogue MIPS constants. Runtime signals include successful ELF segment loading, valid DMA addresses for boot code/data/exception sections, MIPS VM page table population, no wrapper init warnings for bus width, and interrupt status/clear behavior through MIPS wrapper registers.
