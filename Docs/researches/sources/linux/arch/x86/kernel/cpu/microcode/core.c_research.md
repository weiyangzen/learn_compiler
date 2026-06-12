# Research: sources/linux/arch/x86/kernel/cpu/microcode/core.c

## Purpose
This is the generic x86 microcode framework shared by the Intel and AMD backends. It parses command-line policy, dispatches early BSP/AP loading, exposes sysfs state, coordinates late-loading across CPUs, integrates with CPU hotplug and resume, and hosts the vendor-neutral synchronization rules around microcode application.

## Important APIs/Data Structures
- `struct microcode_ops *microcode_ops`: active vendor backend installed by `init_intel_microcode()` or `init_amd_microcode()`.
- `struct ucode_cpu_info ucode_cpu_info[NR_CPUS]`: per-CPU signature and active patch pointer state shared with vendor drivers.
- `struct early_load_data early_data`: BSP old/new revision bookkeeping for early boot.
- `enum sibling_ctrl` and `struct microcode_ctrl`: per-CPU rendezvous state for late loading.
- `microcode_loader_disabled()`, `load_ucode_bsp()`, `load_ucode_ap()`: top-level early-load gate and dispatch entry points.
- `load_late_locked()`, `load_late_stop_cpus()`, `setup_cpus()`: late-load orchestration.
- `microcode_bsp_resume()`, `mc_cpu_online()`, `mc_cpu_down_prep()`: resume and hotplug integration.

## Control Flow
Boot starts with `early_parse_cmdline()` and `microcode_loader_disabled()`, which honor `microcode=...`, hypervisor constraints, and AMD final patch-level restrictions. `load_ucode_bsp()` then dispatches to the vendor-specific BSP loader, while `load_ucode_ap()` handles early AP bring-up with the already-selected blob.

Late loading is sysfs-driven through the `reload` attribute. `load_late_locked()` asks the vendor backend for firmware and whether the update is considered safe (`UCODE_NEW_SAFE`) or only minimally valid (`UCODE_NEW`). If work is needed, `load_late_stop_cpus()` stages firmware if supported, snapshots CPU capabilities, enters `stop_machine_cpuslocked()`, and drives a sibling-aware rendezvous where one primary thread per core loads first and siblings either wait or apply second. Results are aggregated afterward, tainting the kernel for incomplete or unsafe updates.

## Dependencies
- Depends on `internal.h` for the vendor callback interface and early helpers.
- Uses stop-machine, syscore, faux device, firmware, CPU hotplug, cpumasks, APIC/NMI helpers, and sysfs infrastructure.
- Relies on vendor backends for actual patch parsing/application and for flags like `nmi_safe`, `use_nmi`, and `use_staging`.

## Integration Points
- Calls into `intel.c` or `amd.c` through `microcode_ops`.
- Exposes `/sys/devices/system/cpu/microcode/reload` plus per-CPU `microcode/version` and `microcode/processor_flags`.
- Registers syscore resume callbacks and CPUHP online/offline hooks to keep microcode state coherent across suspend and hotplug.
- Uses `find_microcode_in_initrd()` as a shared helper for early blob discovery.

## Risks
- The late-load rendezvous is concurrency-sensitive: timeout handling, offline SMT sibling treatment, and NMI-safe execution paths must remain aligned with backend guarantees.
- Policy differences between safe and unsafe late loads can taint kernels unexpectedly if backend return codes change semantics.
- Because sysfs reload executes a global machine stop, any regression here affects system liveness rather than only the calling CPU.
- Hypervisor detection and AMD final-level blocking are centralized here; mistaken gating can disable valid updates or permit unsupported ones.

## Test/Build Signals
- Build signal: `late_initcall(microcode_init)` wires the framework into boot only when a vendor backend exists and the loader is not disabled.
- Runtime signals: `Current revision`, `Updated early from`, `load: updated on`, timeout, and failure logs provide direct observability.
- Verification signal: `microcode_check(&prev_info)` compares pre/post capability snapshots after late updates.
- Feature signal: sysfs attribute presence and CPU hotplug behavior confirm successful framework initialization.
