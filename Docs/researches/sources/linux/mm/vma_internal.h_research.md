# Research: sources/linux/mm/vma_internal.h

## Purpose

`vma_internal.h` is a private include aggregator for VMA implementation files. It collects the kernel and MM headers required by `vma.c`, `vma_exec.c`, and `vma_init.c`, and documents that the set can be substituted when testing VMA functionality.

## Important APIs/Data Structures

This header does not define new runtime data structures or functions. Its important role is the dependency surface it exposes: backing devices, bit operations, cache flushing, errors, filesystems, huge page support, hugetlb inline helpers, KSM, khugepaged, lists, maple tree, memory policy, MM core types, mmap locks, MM debug helpers, MMU context, mutex/rwsem primitives, pagemap, perf events, personality flags, PFN helpers, RCU, rmap, scheduler signals, security, shmem, swap, uprobes, userfaultfd, page tables, current task access, and TLB helpers.

It also includes the local `"internal.h"` header, which connects the VMA implementation to broader internal MM declarations.

## Control Flow

There is no executable control flow. The include guard `__MM_VMA_INTERNAL_H` ensures the dependency bundle is included once per translation unit. Implementation files include this header before `"vma.h"` so their static and exported VMA code compiles with the required type and helper declarations available.

## Dependencies

The dependency list is intentionally broad because core VMA code touches many subsystems: file mappings, anon-vma/rmap, huge pages, KSM, khugepaged, maple-tree storage, mempolicy, page tables, userfaultfd, security accounting, perf mmap events, uprobe notifications, and TLB flushing. Architecture dependencies enter through `<asm/current.h>` and `<asm/tlb.h>`.

## Integration Points

The integration point is compile-time rather than runtime. `vma.c`, `vma_exec.c`, and `vma_init.c` use this header to avoid repeating a long list of subsystem includes. The comment about substitutability is relevant for isolated VMA tests that may replace this header with a narrower or mocked set of declarations.

## Risks

Because this is a large private dependency bundle, it can hide missing direct includes in implementation files. Adding dependencies here may increase rebuild scope and coupling. Removing a dependency can break configuration-specific code paths that only compile under certain MM, architecture, or debug options. Test substitutes must provide enough declarations to match all code paths being compiled.

## Test/Build Signals

Signals are compile-time only. Successful builds of `vma.c`, `vma_exec.c`, and `vma_init.c` across MMU/NOMMU-adjacent configurations, hugetlb, KSM, userfaultfd, debug VM, and architecture variants validate that this include bundle is sufficient. There are no direct runtime tests for this header.
