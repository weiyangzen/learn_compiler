# Research: sources/linux/arch/mips/kernel/setup.c

## Purpose
This file is the central MIPS architecture-setup implementation. It handles early memory discovery and reservation, initrd handling, boot command-line assembly, crashkernel/vmcore reservation, resource registration, debugfs setup, RNG seeding, DMA coherency parameters, and the top-level `setup_arch()` flow.

## Important APIs/data structures
- Global architecture state: `cpu_data[]`, `mips_machtype`, `mips_io_port_base`, `__kaslr_offset`, `ARCH_PFN_OFFSET`, `kernelsp[]`, `fw_arg0..3`, `mips_debugfs_dir`.
- Early memory/initrd helpers: `detect_memory_region`, `rd_start_early`, `rd_size_early`, `init_initrd`, `maybe_bswap_initrd`, `finalize_initrd`, `bootmem_init`.
- Command-line helpers: `bootcmdline_append`, `bootcmdline_scan_chosen`, `bootcmdline_init`.
- Memory/resource helpers: `arch_mem_init`, `resource_init`, `mips_reserve_vmcore`, `mips_parse_crashkernel`, `request_crashkernel`, `check_kernel_sections_mem`.
- Boot entry points: `setup_arch`, `arch_cpu_finalize_init`, `debugfs_mips`, and early params for `mem`, `memmap`, `coherentio`, and `nocoherentio`.

## Control flow
`setup_arch()` is the main sequence. It probes the CPU and interconnect, initializes PROM support, early consoles, and bug checks, then calls `arch_mem_init()` to perform platform memory discovery, command-line assembly, early parameter parsing, DT reservation scanning, bootmem initialization, vmcore/crashkernel reservation, device-tree setup, DMA reservation, and early memory testing. After that it sets up DMI, SMP topology, resource registration, cache/page-table initialization, dumps memblock state, and imports firmware RNG seed data. Later `arch_cpu_finalize_init()` updates per-CPU delay calibration and late bug checks.

## Dependencies
This file depends on a wide swath of generic kernel subsystems: memblock, initrd, DT, debugfs, kexec/crash dump, DMA mapping, DMI, console setup, and early parameter parsing. It also relies on MIPS platform hooks such as `prom_init()`, `plat_mem_setup()`, `plat_smp_setup()`, `plat_swiotlb_setup()`, and bug-check helpers.

## Integration points
`setup.c` is the integration hub for architecture boot. Nearly every other listed file touches state initialized here: `proc.c` consumes machine/CPU data, `segment.c` uses `mips_debugfs_dir`, relocation code feeds `__kaslr_offset`, and bug-check code is invoked from this setup sequence.

## Risks
This is a broad, boot-critical file. Ordering mistakes between memblock setup, early DT reservation, command-line parsing, and initrd/crashkernel handling can break boot in platform-specific ways. The code also has many configuration forks, so regressions often appear only under particular kernel options or firmware conventions.

## Test/build signals
The strongest signals are successful boot across different firmware styles, memory maps, initrd arrangements, DT usage, and DMA coherency modes. Build signals include compilation across 32/64-bit, NUMA/non-NUMA, DT/non-DT, and initrd/crashkernel configurations.
