# Research: sources/linux/arch/x86/kernel/kvmclock.c

## Purpose
This file implements the KVM paravirtual clocksource, wallclock, and sched_clock backend for x86 guests. It negotiates the appropriate KVM clock MSRs, sets up per-CPU shared pvclock structures, registers a clocksource, and feeds timekeeping and delay calibration from host-provided timing data.

## Important APIs/data structures
- Boot parameters: `kvmclock`, `kvmclock_vsyscall`, parsed via `early_param`.
- Per-CPU/shared state:
  - `hv_clock_boot[]`
  - `wall_clock`
  - `hvclock_mem`
  - `DEFINE_PER_CPU(struct pvclock_vsyscall_time_info *, hv_clock_per_cpu)`
- Time readers: `kvm_get_wallclock()`, `kvm_clock_read()`, `kvm_sched_clock_read()`, `kvm_get_tsc_khz()`.
- Setup helpers: `kvmclock_init_mem()`, `kvmclock_setup_percpu()`, `kvm_setup_vsyscall_timeinfo()`, `kvmclock_init()`.
- Registered clocksource: `static struct clocksource kvm_clock`.

## Control flow
Early boot parses `no-kvmclock` and `no-kvmclock-vsyscall`, then `kvm_setup_vsyscall_timeinfo()` allocates additional shared pvclock storage if the static boot array is too small and, on x86_64, enables PVCLOCK VDSO mode only if CPU0 reports a stable TSC bit. Later `kvmclock_init()` checks KVM availability and negotiated clocksource features, chooses old or new system-time/wallclock MSRs, registers a CPU hotplug state to populate per-CPU pvclock pointers, programs CPU0’s shared pvclock page into the hypervisor, derives sched_clock stability, installs x86 platform calibration/wallclock hooks, presets `lpj`, and finally registers the `kvm-clock` clocksource. Secondary CPUs use the hotplug setup path and optional APIC-local hook to register their own per-CPU clock pages.

## Dependencies
- KVM paravirt feature detection and MSR ABI.
- pvclock helper library (`pvclock_*` functions).
- Clocksource core, VDSO/vclocks integration, CPU hotplug, and memory encryption helpers.
- x86 platform hooks and local APIC init hooks.

## Integration points
- Complements `kvm.c`, which handles the broader KVM guest paravirt feature set.
- Exports `hv_clock_per_cpu` and `kvmclock_disable()` for other KVM guest code.
- Installs `x86_platform` hooks for wallclock, TSC calibration, and sched clock restore.

## Risks
- Shared clock memory must be decrypted in encrypted-guest environments; failures disable kvmclock.
- Stable-TSC assumptions affect both sched_clock stability and VDSO clock mode selection.
- CPU hotplug setup depends on correct per-CPU pointer initialization and no accidental replication of CPU0 state.
- The wallclock set operation is intentionally unsupported and returns `-ENODEV`.

## Test/build signals
- Boot logs should identify the selected KVM clock MSRs and sched offset.
- Successful registration yields a `kvm-clock` clocksource with optional PVCLOCK VDSO mode.
- Hotplugging CPUs should populate additional `hv_clock_per_cpu` mappings without errors.
