# Research: sources/linux/arch/m68k/kernel/setup_mm.c

## Purpose
This file implements architecture setup for MMU-enabled m68k kernels. It parses bootinfo, configures machine-specific early state, initializes memory bookkeeping, exposes CPU/hardware information, and provides NVRAM helpers for supported platforms.

## Important APIs/data structures
Major globals include `m68k_machtype`, `m68k_cputype`, `m68k_fputype`, `m68k_mmutype`, `m68k_memory[]`, `m68k_num_memory`, `m68k_memoffset`, and callback pointers such as `mach_sched_init`, `mach_init_IRQ`, `mach_get_model`, `mach_get_hardware_list`, `mach_reset`, and `mach_halt`. Key functions are `m68k_parse_bootinfo()`, `setup_arch()`, `show_cpuinfo()`, `hardware_proc_show()`, `arch_cpu_finalize_init()`, and the `arch_nvram_ops` methods.

## Control flow
`setup_arch()` optionally parses bootinfo records left by `head.S`, applies CPU/FPU/MMU sanity workarounds, initializes the early MM layout, merges boot parameters and U-Boot command line data, initializes jump labels and early params, dispatches to the board-specific `config_*()` function based on machine type, reserves initrd memory, runs `paging_init()`, and finalizes board extras like NatFeat, Atari STRAM, or Sun3x DVMA. Later helper code populates `/proc/cpuinfo`, `/proc/hardware`, and platform-specific NVRAM operations.

## Dependencies
It depends on many machine headers and board parsers: Amiga, Atari, Mac, Q40, HP300, Apollo, MVME, BVME, Sun3x, ColdFire, and Virt. It also uses memblock, procfs/seq_file, initrd, randomness seeding, and optional NVRAM/ADB support.

## Integration points
`head.S` supplies the early machine and CPU globals consumed here. `setup.c` textually includes this file when `CONFIG_MMU` is set. Machine config functions establish `mach_*` callbacks later used by `ints.c`, `time.c`, `process.c`, and device drivers.

## Risks
This file is a convergence point for many platform-specific assumptions. Bootinfo parsing errors, wrong machine dispatch, or mismatched memory chunk handling can poison the rest of boot. The forward-secrecy wipe of `BI_RNG_SEED` is notable and must stay synchronized with kexec/bootloader expectations.

## Test/build signals
The strongest signals are successful boot across supported MMU machines, correct `/proc/cpuinfo` and `/proc/hardware` output, proper initrd reservation, and working NVRAM access where enabled. Build coverage depends on many optional platform configs.
