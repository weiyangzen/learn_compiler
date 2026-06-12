# Research: sources/linux/arch/powerpc/include/asm/task_size_32.h

## Purpose
User address-space layout constants for 32-bit PowerPC task mappings. The header comment frames it as This decides where the kernel will search for a free chunk of vm space during mmap's.

## Important APIs/Data Structures
Important compile-time constants/macros include `_ASM_POWERPC_TASK_SIZE_32_H`, `MODULES_END`, `MODULES_SIZE`, `MODULES_VADDR`, `MODULES_BASE`, `USER_TOP`, `TASK_SIZE`, `TASK_UNMAPPED_BASE`. Its direct include surface ties it to `linux/sizes.h`. The important contract is how the header names address-space limits, page-table or TLB side effects, and memory-attribute transitions that later MM code must obey.

## Control Flow
Control flow is driven by the surrounding MM code: address or page metadata is checked first, then helpers from this header determine whether to touch user mappings, alter page permissions, flush TLB state, or interpret task-size boundaries before returning to the caller.

## Dependencies
Direct include dependencies are `linux/sizes.h`. Conditional compilation is visibly shaped by `CONFIG_TASK_SIZE`, `CONFIG_KERNEL_START`, `CONFIG_PPC_8xx`, `CONFIG_PAGE_OFFSET`, `CONFIG_MODULES_SIZE`, `CONFIG_PPC_BOOK3S_32`. The MM-facing headers depend on page, MMU, and access-control definitions from the wider architecture tree, and they are only meaningful when the matching low-level assembly and MM implementation exist.

## Integration Points
Integration happens through the MM, DMA/IOMMU, fault, and TLB-management code that consumes these limits, flag bits, and helper routines while modifying live mappings or interpreting user-space addresses.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. MM-facing mistakes are especially dangerous because a bad access check, TLB rule, or task-size constant can become a security bug, data corruption, or intermittent crash.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_TASK_SIZE`, `CONFIG_KERNEL_START`, `CONFIG_PPC_8xx`, `CONFIG_PAGE_OFFSET`, `CONFIG_MODULES_SIZE`, `CONFIG_PPC_BOOK3S_32`. Signals include correct page-attribute transitions, fault-free user copy paths, stable TLB teardown, and expected task address-space boundaries under 32-bit and 64-bit configurations. Because the file is macro-heavy, breakage often appears first as compile-time constant mismatches or preprocessor-driven build failures rather than linker errors.
