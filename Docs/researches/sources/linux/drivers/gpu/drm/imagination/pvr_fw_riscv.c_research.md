# Research: sources/linux/drivers/gpu/drm/imagination/pvr_fw_riscv.c

## Purpose
`pvr_fw_riscv.c` implements processor operations for RISC-V firmware. It processes ELF firmware, fills RISC-V boot data for optional coremem sections, configures FWCORE address remaps, maps firmware objects through the kernel VM, and handles RISC-V interrupt status.

## Important APIs/data structures
The exported operation table is `pvr_fw_defs_riscv`. Internal `struct rogue_riscv_fw_boot_data` stores coremem device virtual addresses, firmware addresses, sizes, and flags. Firmware object address translation uses RISC-V cached or uncached shared-data region bases.

## Control flow
RISC-V init sizes the firmware heap to 32 MiB. Firmware processing calls the common ELF loader, then writes coremem code/data addresses and sizes at the start of firmware data if those objects exist. Wrapper init derives device virtual addresses for code/data objects, programs BOOTLDR_CODE and BOOTLDR_DATA remap registers with fetch/load-store permissions and firmware MMU context, and sets Garten wrapper idle control. IRQ helpers read and clear OS0 event registers.

## Dependencies
The file depends on core firmware helpers, GEM and kernel VM mapping, Rogue RISC-V constants, Rogue CR definitions, ELF processing in `pvr_fw_util.c`, and firmware heap/device address helpers from `pvr_fw.c`.

## Integration points
Core firmware initialization selects `pvr_fw_defs_riscv` for RISC-V devices. `pvr_fw_start()` has RISC-V-specific FWCORE boot register sequencing and BIF catalog setup. Firmware object mapping reuses the kernel VM just like META, while address translation uses RISC-V region bases.

## Risks
Wrapper remap programming assumes firmware object GPU addresses satisfy register alignment constraints; violations are currently warnings. Boot data is written at `fw_data_ptr` without an explicit layout lookup in this file, so firmware layout must match that ABI. Cacheability is encoded in translated firmware address regions, and incorrect flags can break CPU/FW coherency.

## Test/build signals
Build signals include RISC-V Rogue macro availability and operation table linkage. Runtime signals include successful ELF loading, remap register programming without alignment warnings, firmware boot after `ROGUE_CR_FWCORE_BOOT`, and interrupt clear/pending behavior through OS0 event registers.
