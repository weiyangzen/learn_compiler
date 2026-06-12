# Research: sources/linux/arch/powerpc/platforms/pseries/hotplug-cpu.c

## Purpose
This file implements pSeries CPU hotplug and CPU DLPAR support. It handles normal CPU offline/online mechanics, assigns logical CPU IDs for dynamically added processor nodes, coordinates RTAS stop-self semantics, and exposes DRC-index-based add/remove operations for firmware or manual hotplug requests.

## Important APIs/data structures
Key pieces are `node_recorded_ids_map[]` for per-NUMA-node logical CPU ID tracking, `rtas_stop_self_token`, and the main operations `pseries_cpu_disable()`, `pseries_cpu_die()`, `pseries_add_processor()`, `pseries_remove_processor()`, `dlpar_cpu_add()`, `dlpar_cpu_remove()`, and `dlpar_cpu()`. The file also installs an OF reconfiguration notifier and optional `ppc_md.cpu_probe`/`cpu_release` hooks.

## Control flow
At boot, `pseries_cpu_hotplug_init()` verifies firmware support for stop-self and query-stopped-state RTAS services, then installs CPU hotplug callbacks into `smp_ops`. Separately, `pseries_dlpar_init()` allocates per-node CPU-ID masks, snapshots boot-time assignments, and registers the OF reconfiguration notifier. CPU add flow validates the target DRC, acquires it, runs `configure-connector`, attaches new nodes, updates NUMA distance, maps new interrupt-server IDs to free logical CPU slots, and finally onlines the CPUs. Removal flow offlines the logical CPUs, releases the DRC, detaches CPU and possibly cache nodes, and rolls back when later stages fail.

## Dependencies
The file depends on RTAS CPU services, generic CPU hotplug core, OF dynamic reconfiguration, NUMA helpers, XICS/XIVE interrupt controllers, VPA/SLB teardown helpers, and the common DLPAR helpers from `dlpar.c`.

## Integration points
It bridges firmware-driven CPU hotplug into Linux CPU core state, NUMA topology, and device-tree updates. The DLPAR entry point is called from `dlpar.c`, and normal CPU-offline paths use the installed `smp_ops`.

## Risks
Logical CPU ID assignment is constrained by adjacency assumptions for SMT siblings and by node-local reuse policy, making the allocation path subtle. Multiple rollback stages can fail independently during add/remove. The file must coordinate RTAS state, device-tree state, CPU present/online masks, NUMA mappings, and interrupt-controller teardown, so inconsistent partial state is the main operational risk.

## Test/build signals
`machine_arch_initcall(pseries, pseries_dlpar_init)` and the early call to `pseries_cpu_hotplug_init()` are the activation points. Expected runtime signals include working `cpu_probe`/`cpu_release` on supported builds, successful OF attach/detach notifications, and correct online/offline behavior for dynamically added or removed CPUs without leaking stale logical IDs.
