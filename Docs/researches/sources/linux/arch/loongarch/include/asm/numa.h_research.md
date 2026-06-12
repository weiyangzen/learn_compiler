# Research: sources/linux/arch/loongarch/include/asm/numa.h

## Purpose
Defines the LoongArch-side contract for NUMA node mapping helpers. The file comment highlights author: jianmin lv <lvjianmin@loongson.cn> huacai chen <chenhuacai@loongson.cn> copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: NODE_ADDRSPACE_SHIFT, pa_to_nid, nid_to_addrbase
- functions/hooks: numa_clear_node, set_cpuid_to_node, early_numa_add_cpu, numa_add_cpu, numa_remove_cpu, early_cpu_to_node

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as numa_clear_node, set_cpuid_to_node, early_numa_add_cpu, numa_add_cpu, numa_remove_cpu, early_cpu_to_node. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <linux/nodemask.h>
- configuration toggles referenced directly: CONFIG_NUMA, CONFIG_NR_CPUS
- externally provided symbols: numa_off, __initdata, early_numa_add_cpu, numa_add_cpu, numa_remove_cpu, early_cpu_to_node

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
These interfaces describe platform or firmware contracts. If the data layout drifts from what boot firmware or platform code expects, failures usually appear very early and are difficult to recover from.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_NUMA, CONFIG_NR_CPUS. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
