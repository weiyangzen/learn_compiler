# Research: sources/linux/arch/x86/kernel/apic/x2apic_cluster.c

## Purpose
`x2apic_cluster.c` implements the clustered logical-destination x2APIC driver. It groups CPUs by APIC cluster, builds cluster masks, and collapses broadcast/mask IPIs so one logical x2APIC write can target multiple CPUs in the same cluster.

## Important APIs/data structures
- `x86_cpu_to_logical_apicid[]`: array mapping CPUs to logical x2APIC IDs.
- Per-CPU state: `ipi_mask` scratch cpumasks and `cluster_masks` shared per-cluster masks.
- Cluster helpers: `apic_cluster()`, `prefill_clustermask()`, `alloc_clustermask()`.
- CPU hotplug callbacks: `x2apic_prepare_cpu()`, `x2apic_dead_cpu()`.
- IPI routines: `x2apic_send_IPI()`, `__x2apic_send_IPI_mask()`, mask/allbutself helpers.
- Driver object: `apic_x2apic_cluster`.

## Control flow
- `.probe = x2apic_cluster_probe()` accepts only when `x2apic_mode` is enabled, allocates the logical-APIC-ID array, registers a CPU hotplug prepare state, and initializes the current CPU’s logical destination state.
- Each CPU entering the prepare state computes its logical APIC ID, ensures a cluster mask exists, and allocates a per-CPU scratch cpumask.
- Mask sends copy the destination set into a scratch mask, optionally remove self, then iterate by cluster so one logical-destination IPI can cover all CPUs in that cluster.

## Dependencies
- Depends on x2APIC MSR send support via `__x2apic_send_IPI_dest()` and the common APIC-ID mapping helper.
- Uses cpuhotplug state registration and NUMA node-aware allocation.

## Integration points
- Registered in the APIC-driver table for x86-64 probe/OEM selection.
- Supplies logical-destination behavior to the generic APIC subsystem when x2APIC logical cluster mode is chosen.

## Risks
- Shared `cluster_masks` pointers mean lifecycle and hotplug ordering matter; incorrect propagation would misgroup CPUs or miss destinations.
- The optimization assumes clusterable APIC-ID layout (`apicid >> 4`); that is hardware/driver specific.

## Test/build signals
- Runtime log on cpuhp registration failure is the main explicit failure signal.
- Activation requires `x2apic_mode`, so this backend is only observable on systems that successfully switched to x2APIC.
