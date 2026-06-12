# Research: sources/linux/arch/powerpc/include/asm/set_memory.h

## Purpose
Page-attribute mutation interface for changing PowerPC kernel mappings between read/write/execute/present states.

## Important APIs/Data Structures
Key callable entry points include `change_memory_attr`, `set_memory_ro`, `set_memory_rw`, `set_memory_nx`, `set_memory_x`, `set_memory_np`, `set_memory_p`, `set_memory_rox`. Important compile-time constants/macros include `_ASM_POWERPC_SET_MEMORY_H`, `SET_MEMORY_RO`, `SET_MEMORY_RW`, `SET_MEMORY_NX`, `SET_MEMORY_X`, `SET_MEMORY_NP`, `SET_MEMORY_P`, `SET_MEMORY_ROX`. The important contract is how the header names address-space limits, page-table or TLB side effects, and memory-attribute transitions that later MM code must obey.

## Control Flow
Control flow is driven by the surrounding MM code: address or page metadata is checked first, then helpers from this header determine whether to touch user mappings, alter page permissions, flush TLB state, or interpret task-size boundaries before returning to the caller.

## Dependencies
The MM-facing headers depend on page, MMU, and access-control definitions from the wider architecture tree, and they are only meaningful when the matching low-level assembly and MM implementation exist.

## Integration Points
Integration happens through the MM, DMA/IOMMU, fault, and TLB-management code that consumes these limits, flag bits, and helper routines while modifying live mappings or interpreting user-space addresses.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. MM-facing mistakes are especially dangerous because a bad access check, TLB rule, or task-size constant can become a security bug, data corruption, or intermittent crash.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. Signals include correct page-attribute transitions, fault-free user copy paths, stable TLB teardown, and expected task address-space boundaries under 32-bit and 64-bit configurations. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `change_memory_attr`, `set_memory_ro`, `set_memory_rw`, `set_memory_nx`.
