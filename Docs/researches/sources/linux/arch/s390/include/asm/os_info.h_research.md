# Research: sources/linux/arch/s390/include/asm/os_info.h

## Purpose
Defines the memory-resident OS info block exported by s390 kernels for crash tools, reboot flows, and firmware-adjacent consumers.

## Important APIs/data structures
Key types are `struct os_info_entry` and `struct os_info`. Important APIs include `os_info_init()`, `os_info_entry_add_data()`, `os_info_entry_add_val()`, `os_info_crashkernel_add()`, `os_info_csum()`, and, under crash-dump builds, `os_info_old_entry()`/`os_info_old_value()`. Entry indices such as `OS_INFO_VMCOREINFO`, `OS_INFO_REIPL_BLOCK`, and `OS_INFO_IMAGE_PHYS` define the exported payload slots.

## Control flow
The block is initialized, populated slot-by-slot with pointers or scalar values, checksummed, and then exposed through lowcore’s `os_info` pointer. Crash-dump code can later retrieve entries from an older kernel image via the `os_info_old_*` helpers.

## Dependencies
Depends on generic scatter-gather/uio types and on crash-dump configuration for old-kernel access helpers.

## Integration points
Connects boot/reIPL metadata, crashkernel reporting, vmcoreinfo export, KASLR layout reporting, and old-kernel dump inspection. Lowcore contains a dedicated pointer to this structure.

## Risks
This structure is packed and externally consumed, so versioning and checksum behavior matter. Entry numbering is effectively a cross-component ABI, and stale or incorrect values could mislead dump tooling or reboot logic.

## Test/build signals
Signals come from crash tooling successfully discovering expected entries and from reIPL/crashkernel flows using the exported values. Build-time validation is mostly structural.
