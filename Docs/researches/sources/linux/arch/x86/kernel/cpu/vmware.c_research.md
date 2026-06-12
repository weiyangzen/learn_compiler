# Research: sources/linux/arch/x86/kernel/cpu/vmware.c

## Purpose
This file is the VMware guest enablement layer for x86. It detects the hypervisor, selects a hypercall transport, calibrates TSC frequency from the host, enables paravirtual sched-clock and steal-time accounting, and sets VMware-specific capability bits and reboot/hotplug hooks.

## Important APIs/data structures
- `vmware_hypercall_slow()`: low-level hypercall backend supporting I/O port, `vmcall`, and `vmmcall` transports.
- `vmware_platform()`: detection entry point using CPUID or DMI fallback plus a version hypercall probe.
- `vmware_platform_setup()`: initializes host-provided TSC frequency, loop calibration, LAPIC timer calibration, MP-table fallback, and paravirt hooks.
- `struct vmware_steal_time`: per-CPU shared structure for stolen time.
- `vmware_paravirt_ops_setup()`: installs sched_clock and steal-clock integrations.
- Reboot and CPU-hotplug callbacks that register or disable steal-time buffers.

## Control flow
- Detection verifies VMware vendor CPUID leaf `0x40000000`, selects a supported hypercall mode from the features leaf, and logs the chosen mode.
- Setup requests host timing information through `VMWARE_CMD_GETHZ`, converts it into `vmware_tsc_khz`, fills `preset_lpj`, and optionally programs `lapic_timer_period`.
- If paravirt support is enabled, the code builds a TSC-to-ns conversion, optionally registers a VMware sched_clock implementation, tests steal-clock availability, then wires reboot notifiers and CPU hotplug callbacks to register per-CPU steal-time pages.
- Static keys are activated at `arch_initcall` time if steal clock is available, enabling generic paravirt steal accounting paths.

## Dependencies
- Hypervisor abstraction, x86 timer calibration, paravirt/static-call infrastructure, DMI, reboot, EFI, and optional TDX guest support.
- APIC and SMP hooks for boot CPU preparation and online/offline handling.
- VMware hypercall ABI definitions from `asm/vmware.h`.

## Integration points
- Updates `x86_platform.calibrate_tsc` and `x86_platform.calibrate_cpu`.
- Registers `pv_steal_clock` and possibly `paravirt_set_sched_clock()`.
- Sets capability bits such as `X86_FEATURE_TSC_RELIABLE`, `X86_FEATURE_VMCALL`, or `X86_FEATURE_VMW_VMMCALL`.
- Alters SMP boot preparation when VMware steal-time is active.

## Risks
- Hypercall mode selection is foundational; using the wrong transport breaks all higher-level features.
- Timekeeping trust is shifted heavily toward the hypervisor, so bad host behavior can destabilize guest clocks.
- Steal-time registration relies on shared-memory mapping correctness and careful CPU hotplug/reboot cleanup.

## Test/build signals
- Runtime logs expose hypercall mode, TSC frequency, bus clock, and optional steal-time registration per CPU.
- Feature coverage depends on `CONFIG_PARAVIRT`, `CONFIG_SMP`, `CONFIG_X86_LOCAL_APIC`, and optional TDX guest support.
