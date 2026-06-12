# Research: sources/linux/arch/s390/boot/startup.c

## Purpose
This is the top-level C orchestration of the s390 decompressor boot flow. It translates firmware state and command-line policy into concrete memory limits, KASLR choices, virtual layout, decompression targets, page tables, copied bootdata, alternatives, and finally the PSW jump into the decompressed kernel.

## Important APIs/Data Structures
The exported entry point is startup_kernel. Important preserved globals include vm_layout, __abs_lowcore, __memcpy_real_area, VMALLOC_START/END, MODULES_VADDR/END, vmemmap and vmemmap_size, max_mappable, page protection masks, tod_clock_base, stfle_fac_list, and oldmem_data. Important helpers include detect_machine_type, detect_diag288, detect_diag9c, detect_facilities, cmma_init, rescue_initrd, copy_bootdata, kaslr_adjust_relocs, kaslr_adjust_got, setup_ident_map_size, get_vmem_size, setup_kernel_memory_layout, clear_bss_section, setup_vmalloc_size, and kaslr_adjust_vmlinux_info.

## Control Flow
startup_kernel runs a strict sequence: initialize lowcore bookkeeping; fetch the IPL block and UV information; build and parse the command line; reserve decompressor, initrd, and oldmem ranges; detect SCLP, machine, facility, watchdog, and CMMA capabilities; sanitize protected-virtualization state; determine maximum and usable memory; compute virtual layout and optional KASLR offset; save secure IPL data; rescue the initrd if necessary; choose physical kernel and amode31 locations; decompress the image; clear its BSS; patch relocations and GOT entries; build early page tables; copy bootdata into the decompressed image; apply alternatives and early stack protector setup; publish the physical KASLR offset for dumps; and finally lpswe into the decompressed entry point.

## Dependencies
It depends on almost every other boot subsystem in the subset: IPL parameter parsing, UV querying, physmem detection and allocation, KASLR randomization, decompression, vmem setup, SCLP, program-check diagnostics, alternative patching, and stack protector support. It also relies heavily on linker metadata from struct vmlinux_info.

## Integration Points
head.S hands control here once the image is in a safe early state. setup_vmem from vmem.c, physmem_* from physmem_info.c, and deploy_kernel from decompressor.c are the most critical subordinate integrations. The decompressed kernel then expects the adjusted vmlinux_info offsets, copied bootdata sections, and lowcore ASCE fields produced here to be correct.

## Risks
This file is the boot critical path, so sequencing mistakes are dangerous. The comments already call out order constraints around BSS clearing, relocation patching, vmem setup, and bootdata copying; violating those can produce subtle corruption. It also concentrates many hardware-specific policy switches, making configuration-sensitive regressions likely if any early assumption changes.

## Test/Build Signals
The best signals are the boot_debug layout logs and successful progression into jump_to_kernel. Build-time validation is broad because many preserved globals, linker offsets, and imported services must all line up for startup_kernel to compile and link.
