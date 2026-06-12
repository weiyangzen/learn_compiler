# Research: sources/linux/kernel/sched/isolation.c

## Purpose

This file manages housekeeping CPU masks for CPU isolation. It decides which CPUs can receive routine kernel work such as timers, unbound workqueues, kernel threads, managed IRQs, scheduler domains, and nohz_full noise, based on boot parameters and runtime isolation updates.

## Important APIs/Data Structures

- `enum hk_flags` maps housekeeping types to bit flags for domain boot, domain, managed IRQ, and kernel noise.
- `struct housekeeping` stores RCU-protected per-type cpumasks and a flags word.
- `housekeeping_enabled()`, `housekeeping_cpumask()`, `housekeeping_any_cpu()`, `housekeeping_affine()`, and `housekeeping_test_cpu()` are the exported query and affinity helpers.
- `housekeeping_update()` replaces the runtime domain housekeeping mask when cpuset isolation changes.
- `housekeeping_init()` finalizes boot-time memblock masks into kmalloc-backed masks.
- `housekeeping_setup()`, `housekeeping_nohz_full_setup()`, and `housekeeping_isolcpus_setup()` parse `nohz_full=` and `isolcpus=` boot options.
- `housekeeping_overridden` is a static key used to keep the common non-isolated path cheap.

## Control Flow

Boot option handlers parse a CPU list into a non-housekeeping mask, derive the housekeeping staging mask by subtracting isolated CPUs from `cpu_possible_mask`, and ensure at least one present CPU remains. The first setup initializes masks for all requested types. A second setup validates compatibility between `nohz_full=` and `isolcpus=` selections, especially for kernel-noise and domain isolation, then initializes any newly requested types. If kernel-noise isolation is requested, `tick_nohz_full_setup()` receives the non-housekeeping mask.

At scheduler initialization, `housekeeping_init()` enables the static key, starts tick offload when needed, and converts memblock cpumasks to kmalloc cpumasks so later updates can free them normally. At runtime, `housekeeping_update()` derives a trial domain mask from the boot domain mask minus a new isolation mask, validates that it intersects online CPUs, RCU-publishes it, synchronizes, and notifies PCI, memory cgroup, vmstat, workqueue, timer migration, and kthread subsystems.

## Dependencies

The file includes `linux/sched/isolation.h`, `linux/pci.h`, and `sched.h`. It depends on cpumask APIs, RCU pointer publication, static keys, bootmem/memblock allocation, CPU hotplug and cpuset lockdep predicates, sched NUMA CPU selection, workqueue housekeeping updates, timer migration isolation, kthread housekeeping refresh, and nohz_full tick setup.

## Integration Points

Callers use `housekeeping_cpumask()` to pick CPUs for offloadable kernel work and `housekeeping_any_cpu()` to choose a nearby online housekeeping CPU. `housekeeping_affine()` constrains task affinity to housekeeping CPUs for a given work type. `housekeeping_update()` integrates with cpuset domain isolation and propagates changes to subsystems that maintain their own worker or timer placement.

## Risks

The system must always retain at least one viable housekeeping CPU, or timers and kernel work can be stranded. The boot parameter compatibility checks prevent mismatched nohz_full/domain masks that would break timer migration assumptions. RCU and lockdep rules are important for domain mask dereference because cpuset partition changes can replace the mask. Runtime update failures after mask publication are warned but not rolled back for several subsystem notifications.

## Test/Build Signals

Build signals include configurations with and without lockdep, CPU hotplug, cpusets, and nohz_full. Runtime validation includes booting with `nohz_full=`, `isolcpus=`, `isolcpus=nohz,`, `isolcpus=domain,`, and `isolcpus=managed_irq,`, checking warning messages for invalid masks, verifying isolated CPUs are excluded from unbound work/timer/kthread placement, and exercising cpuset isolation updates through `housekeeping_update()`.
