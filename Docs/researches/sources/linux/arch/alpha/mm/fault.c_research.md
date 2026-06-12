# Research: sources/linux/arch/alpha/mm/fault.c

## Purpose
Implements Alpha page-fault handling, including ASN-aware MM context reload, VMA permission checks, kernel exception-table fixups, and optional vmalloc fault synchronization for large-vmalloc builds.

## Important APIs/Data Structures
- Macros/constants such as `__EXTERN_INLINE` and `dpf_reg`: they shape the implementation details or calling contract.

## Control Flow
The main path is `do_page_fault()`: it optionally suppresses legacy prefetch faults, rejects faults when there is no usable `current->mm`, routes the access into `lock_mm_and_find_vma()`, validates the attempted access against `vm_flags`, and then hands the fault to `handle_mm_fault()`. The return path branches into retry, completed, OOM, SIGBUS, SIGSEGV, exception-table fixup, or fatal kernel-oops handling. `__load_new_mm_context()` is the supporting helper that allocates a fresh ASN/PTBR pair and reloads the current PCB.

## Dependencies
- Header dependencies: `linux/sched/signal.h`, `linux/kernel.h`, `linux/mm.h`, `asm/io.h`, `asm/mmu_context.h`, and `asm/tlbflush.h`.
- Configuration coupling: `CONFIG_SMP` and `CONFIG_ALPHA_LARGE_VMALLOC`.

## Integration Points
This file sits on the boundary between Alpha trap handling and the generic Linux MM subsystem. It consumes Alpha MMU-context helpers and TLB helpers, reports software page-fault events through `perf_sw_event()`, and uses generic signal delivery and exception-table repair to integrate kernel and user fault handling.

## Risks
- The implementation is architecture-specific and often interacts with low-level CPU state, so portability and maintainability are weaker than in generic C helpers.
- Error and corner-case paths are security- and stability-sensitive here: a bug can manifest as silent corruption, incorrect signal delivery, or hard crashes very early in boot or fault handling.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_SMP` and `CONFIG_ALPHA_LARGE_VMALLOC`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
