# Research: sources/linux/arch/loongarch/include/asm/topology.h

## Purpose
Provides LoongArch NUMA and CPU topology hooks so generic scheduler and topology code can query package/core/node placement.

## Important APIs/Data Structures
Key types: `pci_bus`, `cpumask`. Notable macros/constants: `__ASM_TOPOLOGY_H`, `cpumask_of_node`, `cpumask_of_pcibus`, `node_distance`, `pcibus_to_node`, `topology_physical_package_id`, `topology_core_id`, `topology_core_cpumask`, `topology_sibling_cpumask`. Key entry points: `pcibus_to_node`, `__node_distance`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `pcibus_to_node`, `__node_distance`. Behavior changes materially under configuration guards such as `CONFIG_NUMA`, `CONFIG_SMP`.

## Dependencies
Direct dependencies visible in this file include `linux/smp.h`, `asm/numa.h`, `asm-generic/topology.h`. Important configuration gates are `CONFIG_NUMA`, `CONFIG_SMP`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_NUMA`, `CONFIG_SMP`.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
