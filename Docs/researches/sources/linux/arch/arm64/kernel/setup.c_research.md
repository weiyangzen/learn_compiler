# Research: sources/linux/arch/arm64/kernel/setup.c

## Purpose
- Drives arm64 architecture setup during early boot: FDT discovery, memblock/resource registration, paging and ACPI/DT initialization, PSCI/RSI bring-up, CPU topology hashing, and panic diagnostics.
- Establishes the base architectural environment before generic kernel subsystems fully take over.

## Important APIs/Data Structures
- Boot globals: `__fdt_pointer`, `mmu_enabled_at_boot`, `boot_args`, `mpidr_hash`, `__cpu_logical_map`.
- Early setup functions: `smp_setup_processor_id()`, `setup_machine_fdt()`, `request_standard_resources()`, `setup_arch()`, `smp_build_mpidr_hash()`.
- Initcalls: `reserve_memblock_reserved_regions()`, `register_arm64_panic_block()`, `check_mmu_enabled_at_boot()`.

## Control Flow
- `setup_arch()` sequences early fixmaps/ioremap, DT parsing, static-key init, early params, dynamic SCS init, DAIF unmasking, idmap uninstall, EFI/ACPI/DT selection, memblock and paging setup, KASAN, resource registration, PSCI init, RSI init, CPU ops setup, CPU discovery, and MPIDR hash computation.
- Resource setup publishes kernel code/data and all memblock regions into the iomem tree, then splits reserved subranges in a later initcall.
- Boot-time sanity checks warn about nonzero x1-x3 boot args and panic if non-EFI boot arrived with MMU enabled.

## Dependencies
- Depends on virtually every early arm64 boot subsystem: fixmap, DT/ACPI, EFI, memblock, paging, KASAN, PSCI, RSI, SMP, CPU ops, DAIF handling, and panic notifier chains.
- Consumes symbols and helpers from low-level boot code and architecture capability setup.

## Integration Points
- Invoked by generic kernel startup as the arm64 `setup_arch()` implementation.
- Feeds later SMP, hotplug, panic, and resource-management paths with initialized topology and resource data.

## Risks
- Early-boot ordering is strict; many calls here assume previous page-table, fixmap, or device-tree state is already valid.
- Mis-parsed FDT or broken bootloader state results in loops, warnings, or hard panics very early in boot.
- The MPIDR hash must remain collision-free enough for CPU indexing assumptions elsewhere.

## Test/Build Signals
- Boot logs from `pr_info`/`pr_warn`/`pr_crit` provide rich early validation signals, including machine model, CPU ID, MPIDR hash anomalies, and boot protocol violations.
- Multiple initcalls make behavior observable beyond the earliest boot phase as well.

