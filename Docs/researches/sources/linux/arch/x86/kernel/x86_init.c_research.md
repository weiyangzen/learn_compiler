# Research: sources/linux/arch/x86/kernel/x86_init.c

## Purpose
This file provides the default x86 initialization operation tables used by the architecture during early boot and platform setup.

## Important APIs/data structures
- Small default helpers: `x86_init_noop()`, `x86_init_uint_noop()`, `bool_x86_init_noop()`, `x86_op_int_noop()`, RTC noops, and IOMMU/encryption noops.
- `struct x86_init_ops x86_init`: default function table for resources, MP parsing, IRQ init, OEM hooks, paging, timers, IOMMU, PCI, hypervisor hooks, and ACPI roots.
- `struct x86_cpuinit_ops x86_cpuinit`: per-CPU bring-up defaults.
- `struct x86_platform_ops x86_platform`: platform services such as calibration, wallclock access, NMI handling, real-mode setup, and guest memory-encryption hooks.
- `struct x86_apic_ops x86_apic_ops`: default APIC-related operations.

## Control flow
- The file is mostly declarative: it populates operation tables with either concrete default implementations or noops.
- `x86_wallclock_init()` is the one notable logic path; it checks for a devicetree RTC node compatible with `motorola,mc146818`, and if the node is disabled it replaces wallclock get/set hooks with noops.
- During boot, other architecture code consumes these global tables and may override fields for platform- or hypervisor-specific behavior.

## Dependencies
- Broad x86 platform support: DMI, PCI, ACPI, BIOS/EBDA, MP tables, APIC/IO-APIC, E820 memory discovery, HPET/TSC calibration, IOMMU, irqdomain, real-mode setup, and paravirt hooks.
- Several function pointers refer to implementations in other x86 files such as `native_calibrate_cpu_early`, `native_calibrate_tsc`, `setup_boot_APIC_clock`, and `reserve_real_mode`.

## Integration points
- This file is effectively the central registry of default x86 architecture operations.
- `tsc.c` integrates through `x86_platform.calibrate_cpu`, `calibrate_tsc`, `save_sched_clock_state`, and `restore_sched_clock_state`.
- Machine-specific setup code can override parts of `x86_init`, `x86_platform`, and `x86_apic_ops` to customize behavior.

## Risks
- Because many later boot paths dereference these function tables, incorrect defaults can redirect major platform initialization into noops or incompatible helpers.
- The RTC devicetree override shows cross-firmware interaction; if detection is wrong, persistent clock support disappears.
- The file mixes `__initdata`, `__ro_after_init`, and exported globals, so lifetime and mutability assumptions matter.

## Test/build signals
- `x86_platform` is exported with `EXPORT_SYMBOL_GPL`, signaling external x86 code consumes it directly.
- Build/runtime variation depends on configuration and on later platform code overriding these defaults.
- The file itself has little logging; validation is mostly indirect through successful downstream initialization stages.
