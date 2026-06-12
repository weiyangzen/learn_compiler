# Research: sources/linux/samples/pktgen/pktgen_sample06_numa_awared_queue_irq_affinity.sh

## Purpose
Demonstrate NUMA-aware pktgen queue selection by binding selected interface IRQs to CPUs from the interface's NUMA node and mapping queues one-to-one.

## Important APIs/Data Structures
Uses helper functions `get_iface_node`, `get_iface_irqs`, `get_node_cpus`, plus pktgen `queue_map_min`, `queue_map_max`, and `QUEUE_MAP_CPU`. Arrays `irq_array` and `cpu_array` drive IRQ and thread placement.

## Control Flow
The script derives the interface NUMA node, IRQs, and CPUs; checks that requested threads fit both arrays; sets destination defaults; resets pktgen unless appending; then for each worker writes `/proc/irq/.../smp_affinity_list`, configures `DEV@cpu`, maps it to a queue index, starts pktgen, and prints results.

## Dependencies
Requires root, writable IRQ affinity procfs, pktgen procfs, and helper support for topology discovery.

## Integration Points
Touches both pktgen and kernel IRQ affinity controls.

## Risks
It changes live IRQ affinity and can disrupt unrelated traffic. The script assumes IRQ order matches queue order.

## Test/Build Signals
No build step. Signals include logged affinity values and pktgen result summaries.
