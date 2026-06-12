# Research: sources/linux/arch/s390/kernel/setup.c

## Purpose
- Owns early s390 architecture bring-up after decompression: lowcore setup, memory reservation, AMODE31 relocation, console defaults, crash dump preparation, and the final handoff into SMP, topology, paging, and device-facing initialization.

## Important APIs and Data Structures
- `setup_arch(char **cmdline_p)`: top-level architecture bootstrap sequence invoked from generic kernel init.
- `setup_lowcore()`: allocates and installs the boot CPU lowcore, restart PSWs, restart stacks, and absolute lowcore restart metadata.
- `reserve_*()` helpers: mark decompressor page tables, kernel image, initrd, certificate list, crash kernel, physmem metadata, and lowcore ranges in memblock.
- `relocate_amode31_section()` and `setup_cr()`: move the `.amode31` region below 2 GiB and repoint control-register backing structures.
- Global boot data such as `physmem_info`, `vm_layout`, `stfle_fac_list`, `oldmem_data`, `lowcore_ptr[]`, and AMODE31 control tables anchor later s390 subsystems.

## Control Flow
- `condev=` and `conmode=` early parameters populate console identity before driver probing.
- `setup_arch()` prints machine mode, consumes decompressor ring-buffer messages, exposes the merged command line, and initializes generic MM state.
- Boot memory is reserved before full memblock population, then `memblock_add_physmem_info()` imports usable/online ranges, `setup_memory_end()` fixes `max_pfn`, and `setup_memory()` initializes storage keys.
- The AMODE31 section is relocated, control registers are rewritten, protected virtualization state is initialized via `setup_uv()`, crash-kernel reservations are made, and dump CPUs may be harvested before normal CPU/device setup continues.
- The tail of `setup_arch()` builds resources, lowcore, CPU masks, NUMA/topology state, page tables, default console, alternative instructions, dump-device support, and randomness before returning.

## Dependencies
- Linux early boot services: `memblock`, `resource`, `initrd`, `jump_label`, `dma_contiguous_reserve`, `paging_init`, and crash dump helpers.
- s390 platform code: SCLP, IPL/report blocks, lowcore/absolute lowcore mapping, AMODE31 diagnostics, UV setup, topology/SMP discovery, secure IPL status, and no-spec alternatives.
- Console selection depends on VM/KVM/native machine detection plus configured 3215/3270/SCLP/HVC console drivers.

## Integration Points
- Exports `console_mode`, `console_devno`, `console_irq`, `vm_layout`, `VMALLOC_START/END`, `vmemmap`, `zlib_dfltcc_support`, `stfle_fac_list`, and `lowcore_ptr[]` for other arch code.
- Hands off to `smp_detect_cpus()`, `topology_init_early()`, `numa_setup()`, `paging_init()`, `setup_protection_map()`, `setup_uv()`, and `apply_alternative_instructions()`.
- Crash dump logic coordinates with `oldmem_data`, `crashk_res`, `smp_save_dump_secondary_cpus()`, and `os_info_crashkernel_add()`.

## Risks
- Ordering is critical: reserving or relocating memory too late can corrupt the kernel image, initrd, crash kernel, or AMODE31 text/data.
- Lowcore and restart-path setup is per-architecture and failure-sensitive; wrong PSWs, stacks, or prefix mapping would break interrupts and restart handling.
- Console auto-detection mixes CP commands and driver configuration, so mismatched firmware/reporting can route output to the wrong console backend.

## Test/Build Signals
- Boot-time signals are the `pr_info()`/`pr_notice()` messages emitted from `setup_arch()`, memory sizing, Secure IPL logging, and crash-kernel reservation diagnostics.
- The file is built into `arch/s390/kernel/` unconditionally and depends on link-script-provided symbols such as `_stext`, `_end`, `__samode31`, and AMODE31 reference tables.
- Correct behavior is indirectly validated by successful boot progression into paging, CPU bring-up, console output, and later s390 subsystems that consume exported boot data.
