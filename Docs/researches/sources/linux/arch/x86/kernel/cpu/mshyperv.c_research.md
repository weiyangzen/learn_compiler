# Research: sources/linux/arch/x86/kernel/cpu/mshyperv.c

## Purpose
This file is the x86 architecture-side integration layer for Microsoft Hyper-V. It detects Hyper-V, reads hypervisor feature leaves and MSRs, installs interrupt handlers and machine hooks, adapts SMP boot and clock behavior, handles nested/paravisor/isolation cases, and exposes Hyper-V helper routines used by other subsystems.

## Important APIs/Data Structures
- Global state: `bool hv_nested`, `struct ms_hyperv_info ms_hyperv`.
- MSR helpers: `hv_get_non_nested_msr()`, `hv_set_non_nested_msr()`, `hv_get_msr()`, `hv_set_msr()`.
- Interrupt handlers: `sysvec_hyperv_callback`, `sysvec_hyperv_stimer0`.
- Registration helpers: `hv_setup_*_handler()` / `hv_remove_*_handler()` for VMBus, stimer, kexec, and crash callbacks.
- Platform detection/init: `ms_hyperv_platform()`, `ms_hyperv_init_platform()`.
- SMP and lifecycle hooks: `hv_smp_prepare_boot_cpu()`, `hv_smp_prepare_cpus()`, `hv_machine_shutdown()`, `hv_guest_crash_shutdown()`.
- Hypervisor descriptor: `const struct hypervisor_x86 x86_hyper_ms_hyperv`.

## Control Flow
Detection begins in `ms_hyperv_platform()`, which validates the hypervisor CPUID vendor string and mandatory Hyper-V MSRs. If matched, the x86 hypervisor framework later calls `ms_hyperv_init_platform()`, which reads feature/hint/isolation leaves, configures clock calibration, NMI handling, power/shutdown hooks, APIC/x2APIC behavior, and Hyper-V-specific initialization such as clocksource and MMU hooks. Runtime interrupts then arrive through dedicated system vectors that forward to registered handlers and optionally perform Hyper-V-specific EOI behavior.

## Dependencies
- Uses extensive x86 platform hooks, APIC, NMI, clocksource, Hyper-V headers, EFI/ACPI integration, kexec/crash paths, and confidential-computing helpers.
- Depends on `CONFIG_HYPERV`, `CONFIG_SMP`, `CONFIG_X86_LOCAL_APIC`, `CONFIG_X86_X2APIC`, and isolation-specific options for many paths.
- Relies on CPUID leaves and Hyper-V synthetic MSRs defined in Hyper-V headers.

## Integration Points
- Registers as `x86_hyper_ms_hyperv`, integrating with the x86 hypervisor selection framework.
- Exposes helper symbols like `hv_get_msr()`, `hv_set_msr()`, and `hv_get_hypervisor_version()` to other Hyper-V-aware code.
- Installs system vectors for Hyper-V callbacks, reenlightenment, and direct-mode stimer0.
- Overrides platform hooks for shutdown, crash handling, clock calibration, sched_clock save/restore, AP bring-up, ACPI reduced-hardware init, and APIC behavior.

## Risks
- This file mixes many Hyper-V modes: root partition, guest, nested guest, paravisor, SEV-SNP, TDX, and VBS. Small condition errors can break only one virtualization mode and be hard to notice.
- Handler registration is pointer-based and intentionally does not deallocate interrupt gates; misuse can leave stale callbacks.
- Hypercall/MSR access must respect nested/paravisor remapping rules or the wrong virtualization layer receives requests.
- Platform-hook overrides are global and invasive; regressions affect boot, timekeeping, shutdown, and SMP bring-up.

## Test/Build Signals
- Build signal: `x86_hyper_ms_hyperv` is only meaningful when the x86 hypervisor framework compiles this descriptor.
- Runtime signals: detailed `pr_info` logs print Hyper-V privilege flags, hints, nested features, isolation configuration, reserved vectors, LAPIC frequency, and nested-status messages.
- Feature signal: successful installation of Hyper-V sysvec handlers and clocksource hooks indicates the platform path ran.
- Error signal: missing mandatory HYPERCALL or VP_INDEX MSRs abort detection early with warnings.
