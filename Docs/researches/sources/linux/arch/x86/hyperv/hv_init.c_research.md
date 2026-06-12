# Research: sources/linux/arch/x86/hyperv/hv_init.c

## Purpose
This file is the main x86 Hyper-V initialization and teardown module. It sets up hypercalls, VP assist pages, CPU hotplug hooks, reenlightenment, suspend/resume handling, timer integration, and root-partition-specific platform hooks.

## Important APIs/Data Structures
- `hv_std_hypercall()` is the x86-64 hypercall trampoline caller backed by a static call target.
- `hv_cpu_init()` and `hv_cpu_die()` manage per-CPU Hyper-V state such as VP assist pages, stimer vector updates, and GHCB mapping.
- `hyperv_init()` is the primary bring-up path; `hyperv_cleanup()` undoes the guest ID and hypercall/TSC-page setup for kexec/kdump.
- `set_hv_tscchange_cb()` and `clear_hv_tscchange_cb()` manage reenlightenment notifications.

## Control Flow
- `hyperv_init()` first verifies the hypervisor type and common Hyper-V initialization, then allocates VP assist/GHCB state, installs CPU hotplug callbacks, programs the guest OS ID, and sets up the hypercall page unless the guest uses pure TDX GHCI.
- For root partitions it enables the hypercall page, copies the hypervisor-provided code into executable guest memory, remaps the TSC clocksource, and initializes root crash support.
- It then installs timer, APIC, PCI, syscore, MSI-domain, extended-capability, and VTL-mode hooks.
- Suspend/resume temporarily disables and later restores the hypercall page and CPU0 state, while CPU hotplug callbacks clean up assist pages, GHCB mappings, and reenlightenment targeting.

## Dependencies
- Relies on common Hyper-V code, APIC hooks, Hyper-V timers, syscore, cpuhotplug, kexec, and isolation/IVM helpers.
- Uses direct MSR programming for guest ID, hypercall page, TSC emulation, and reenlightenment control.

## Integration Points
- Central coordinator for `hv_apic.c`, `hv_crash.c`, `hv_vtl.c`, `irqdomain.c`, `ivm.c`, and timer code.
- Exports symbols such as `hv_hypercall_pg`, `hv_vp_assist_page`, `hyperv_stop_tsc_emulation()`, `hv_is_hyperv_initialized()`, and `hv_apicid_to_vp_index()`.

## Risks
- Many branches depend on guest type: root vs child, TDX vs SNP, paravisor vs none. Cross-product regressions are plausible.
- Hypercall-page lifetime must remain correct across hibernation and kexec paths.
- Incorrect CPU hotplug cleanup can leave stale assist-page or reenlightenment state that affects interrupts and timekeeping.

## Test/Build Signals
- Runtime logs and successful guest boot under Hyper-V are the primary signals.
- Valuable tests include CPU hotplug, hibernation, reenlightenment/TSC-change handling, root-partition MSI setup, and isolated-VM bring-up with and without a paravisor.
