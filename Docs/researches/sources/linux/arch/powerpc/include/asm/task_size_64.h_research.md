# Research: sources/linux/arch/powerpc/include/asm/task_size_64.h

## Purpose
User address-space and context-size layout constants for 64-bit PowerPC task mappings. The header comment frames it as 64-bit user address space can have multiple limits For now supported values are: With 52 bits in the address we can support up to 4PB of range.

## Important APIs/Data Structures
Important compile-time constants/macros include `_ASM_POWERPC_TASK_SIZE_64_H`, `TASK_SIZE_64TB`, `TASK_SIZE_128TB`, `TASK_SIZE_512TB`, `TASK_SIZE_1PB`, `TASK_SIZE_2PB`, `TASK_SIZE_4PB`, `TASK_SIZE_USER64`. The important contract is how the header names address-space limits, page-table or TLB side effects, and memory-attribute transitions that later MM code must obey.

## Control Flow
Control flow is driven by the surrounding MM code: address or page metadata is checked first, then helpers from this header determine whether to touch user mappings, alter page permissions, flush TLB state, or interpret task-size boundaries before returning to the caller.

## Dependencies
Conditional compilation is visibly shaped by `CONFIG_PPC_64K_PAGES`, `CONFIG_PPC_BOOK3S_64`. The MM-facing headers depend on page, MMU, and access-control definitions from the wider architecture tree, and they are only meaningful when the matching low-level assembly and MM implementation exist.

## Integration Points
Integration happens through the MM, DMA/IOMMU, fault, and TLB-management code that consumes these limits, flag bits, and helper routines while modifying live mappings or interpreting user-space addresses.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. MM-facing mistakes are especially dangerous because a bad access check, TLB rule, or task-size constant can become a security bug, data corruption, or intermittent crash.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC_64K_PAGES`, `CONFIG_PPC_BOOK3S_64`. Signals include correct page-attribute transitions, fault-free user copy paths, stable TLB teardown, and expected task address-space boundaries under 32-bit and 64-bit configurations. Because the file is macro-heavy, breakage often appears first as compile-time constant mismatches or preprocessor-driven build failures rather than linker errors.
