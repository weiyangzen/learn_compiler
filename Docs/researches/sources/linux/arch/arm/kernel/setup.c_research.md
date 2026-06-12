# Research: sources/linux/arch/arm/kernel/setup.c

## Purpose
This is the central ARM architecture setup file. It identifies the CPU and machine, computes cache and hwcap state, sets up memory resources, handles early boot parameters, initializes restart handling, selects SMP operations, and populates `/proc/cpuinfo`.

## Important APIs/data structures
- Core setup: `setup_arch()`, `setup_processor()`, `cpu_init()`, `smp_setup_processor_id()`.
- CPU feature/hwcap logic: `cpu_architecture()`, `cacheid_init()`, `cpuid_init_hwcaps()`, `elf_hwcap_fixup()`, `patch_aeabi_idiv()`.
- Memory and resources: `arm_add_memory()`, `early_mem()`, `request_standard_resources()`, `reserve_crashkernel()`.
- Machine integration: `customize_machine()`, `init_machine_late()`, `hyp_mode_check()`.
- SMP helpers: `smp_build_mpidr_hash()`, `lookup_processor()`.
- Procfs export: `cpuinfo_op` and `c_show()`.
- Key globals: `processor_id`, `__machine_arch_type`, `cacheid`, `elf_hwcap`, `elf_hwcap2`, `machine_desc`, `mpidr_hash`, `cpu_data`.

## Control flow
Early setup identifies the CPU via `lookup_processor()`, initializes CPU method tables, derives HWCAP bits from cpuid registers, optionally patches software division helpers into hardware `sdiv/udiv`, adjusts hwcap quirks, and initializes cache-type metadata.

`setup_arch()` then discovers the machine descriptor through FDT or ATAGs, sets up early fixmaps/ioremap, parses early parameters, initializes lowmem/memblock state, paging, KASAN, standard resources, restart handlers, device tree, CPU maps, PSCI, and possibly SMP ops. It ends with crashkernel reservation, console setup, and optional machine early hooks.

Later initcalls customize the machine and derive a final serial number. Separate logic exposes architecture and feature data through `/proc/cpuinfo`.

## Dependencies
- Broad dependency surface: FDT/OF, memblock, kexec, EFI, PSCI, Xen, cache/TLB setup, machine descriptors, ARM proc tables, and restart/reboot infrastructure.
- Relies on external processor tables built from `arch/arm/mm/proc-*.S`.

## Integration points
- This file is the main bridge between generic kernel boot and ARM machine-specific code.
- Selects `psci_smp_ops` or machine-provided SMP ops.
- Publishes runtime CPU/machine identity to procfs and global ARM symbols consumed throughout the architecture code.

## Risks
- Order of initialization is critical; early memory, CPU mode, cache state, and DT parsing all depend on careful sequencing.
- HW capability advertisement must match real CPU behavior or userspace and kernel optimizations can misbehave.
- Resource reservation and crashkernel calculations are easy places for platform-specific bugs.

## Test/build signals
- Rich config sensitivity: `CONFIG_MMU`, `CONFIG_SMP`, `CONFIG_ARM_PATCH_IDIV`, `CONFIG_CRASH_RESERVE`, `CONFIG_ARM_VIRT_EXT`, `CONFIG_HAVE_PROC_CPU`, and many more.
- Primary runtime signals are boot logs (`CPU:`, memory/resource messages, HYP mode messages), correct `/proc/cpuinfo` output, successful DT/ATAG machine selection, and working secondary CPU bring-up.
