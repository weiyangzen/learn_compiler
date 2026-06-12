# Research: sources/linux/arch/powerpc/include/asm/sparsemem.h

## Purpose
Sparse memory and memory-hotplug glue for PowerPC section sizing and NUMA section mapping. The header comment frames it as SECTION_SIZE_BITS		2^N: how big each section will be MAX_PHYSMEM_BITS		2^N: how much memory we can have in that space.

## Important APIs/Data Structures
Key callable entry points include `remove_section_mapping`, `memory_add_physaddr_to_nid`, `hot_add_scn_to_nid`. Important compile-time constants/macros include `_ASM_POWERPC_SPARSEMEM_H`, `SECTION_SIZE_BITS`, `memory_add_physaddr_to_nid`. The important contract is how the header names address-space limits, page-table or TLB side effects, and memory-attribute transitions that later MM code must obey.

## Control Flow
Control flow is driven by the surrounding MM code: address or page metadata is checked first, then helpers from this header determine whether to touch user mappings, alter page permissions, flush TLB state, or interpret task-size boundaries before returning to the caller.

## Dependencies
Conditional compilation is visibly shaped by `CONFIG_SPARSEMEM`, `CONFIG_MEMORY_HOTPLUG`, `CONFIG_NUMA`. The MM-facing headers depend on page, MMU, and access-control definitions from the wider architecture tree, and they are only meaningful when the matching low-level assembly and MM implementation exist.

## Integration Points
Integration happens through the MM, DMA/IOMMU, fault, and TLB-management code that consumes these limits, flag bits, and helper routines while modifying live mappings or interpreting user-space addresses.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. MM-facing mistakes are especially dangerous because a bad access check, TLB rule, or task-size constant can become a security bug, data corruption, or intermittent crash.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_SPARSEMEM`, `CONFIG_MEMORY_HOTPLUG`, `CONFIG_NUMA`. Signals include correct page-attribute transitions, fault-free user copy paths, stable TLB teardown, and expected task address-space boundaries under 32-bit and 64-bit configurations. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `remove_section_mapping`, `memory_add_physaddr_to_nid`, `hot_add_scn_to_nid`.
