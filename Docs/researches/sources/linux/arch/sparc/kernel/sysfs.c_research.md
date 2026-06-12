# Research: sources/linux/arch/sparc/kernel/sysfs.c

## Purpose
This file provides SPARC64 CPU topology and MMU-stat sysfs attributes. It exposes cache sizes, clock rate, and optionally Sun4v hypervisor MMU statistics under CPU devices, and hooks attribute creation/removal into the CPU hotplug lifecycle.

## Important APIs/data structures
- Per-CPU MMU stats storage: `DEFINE_PER_CPU(struct hv_mmu_statistics, mmu_stats)`.
- Generated read-only MMU-stat attributes via `SHOW_MMUSTAT_ULONG(...)`.
- Enable control: `show_mmustat_enable()`, `store_mmustat_enable()`, `read_mmustat_enable()`, `write_mmustat_enable()`.
- Attribute groups: `mmu_stat_attrs[]`, `mmu_stat_group`.
- CPU core attributes generated from `cpu_data`: `clock_tick`, `l1_*`, `l2_*`.
- CPU lifecycle hooks: `register_cpu_online()`, `unregister_cpu_online()`, `check_mmu_stats()`, `topology_init()`.
- Per-CPU devices: `DEFINE_PER_CPU(struct cpu, cpu_devices)`.

## Control flow
- `topology_init()` first probes whether hypervisor MMU stats are supported using `sun4v_mmustat_info()`.
- It registers each possible CPU’s `struct cpu` device and then installs a dynamic CPU hotplug state with `cpuhp_setup_state()`.
- When a CPU comes online, `register_cpu_online()` creates the standard CPU-data attributes and, if supported, adds the `mmustat_enable` file plus the `mmu_stats` attribute group.
- Reads of `mmustat_enable` invoke `work_on_cpu()` to query the target CPU’s hypervisor MMU-stat configuration. Writes similarly remote-execute a configuration change that points the hypervisor at the per-CPU stats buffer or disables collection.

## Dependencies
- Generic device, CPU, sysfs, and CPU hotplug frameworks.
- SPARC CPU data structures from `<asm/cpudata.h>`.
- Sun4v hypervisor MMU-stat interfaces.

## Integration points
- Enhances each CPU device in sysfs with SPARC-specific observability.
- Depends on `cpu_data()` values populated by SMP/CPU discovery code and on hypervisor support detection from the SPARC platform layer.
- `work_on_cpu()` integration ensures per-CPU MMU-stat operations execute on the intended target CPU.

## Risks
- MMU-stat support is hypervisor-specific; partial support or HV errors are surfaced as generic `-EIO`/absence of attributes.
- The sysfs layer assumes `dev->id` matches CPU number for both MMU-stat and CPU-data lookups.
- Hotplug removal only removes files under `CONFIG_HOTPLUG_CPU`; lifecycle assumptions must stay aligned with Kconfig.

## Test/build signals
- Build signals include successful registration of the `subsys_initcall(topology_init)`.
- Runtime verification includes presence of CPU sysfs files and, on Sun4v, readable/writable `mmustat_enable` plus populated `mmu_stats/` attributes.
- Hotplug online/offline transitions should add/remove attributes cleanly.
