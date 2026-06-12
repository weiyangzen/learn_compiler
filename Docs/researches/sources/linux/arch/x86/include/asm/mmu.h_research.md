# Research: sources/linux/arch/x86/include/asm/mmu.h

## Purpose
Defines x86 `mm_context_t`, the architecture-specific state attached to each `mm_struct` beyond the generic memory-management core.

## Important APIs/Data Structures
- `MM_CONTEXT_*` flag bits label x86-specific properties such as IA32 uprobes, vsyscall availability, LAM restrictions, and `mm_cpumask` tracking.
- `mm_context_t` holds `ctx_id`, `tlb_gen`, optional LDT state, LAM state, vDSO pointers, RDPMC permission state, pkey allocation state, and global-ASID metadata.
- `INIT_MM_CONTEXT(mm)` and `leave_mm()` are the visible initialization and CPU-state transition hooks.

## Control Flow
- The `ctx_id` and `tlb_gen` fields support TLB invalidation bookkeeping, with comments documenting the 'update page tables, bump generation, then flush' model.
- Optional substructures appear only when the relevant x86 feature is configured: LDT support, address masking, pkeys, and broadcast TLB flush support all extend the context.

## Dependencies
- Depends on mutexes, rwsems, atomics, and generic MM types.
- Feature-specific fields rely on `CONFIG_MODIFY_LDT_SYSCALL`, `CONFIG_ADDRESS_MASKING`, `CONFIG_X86_INTEL_MEMORY_PROTECTION_KEYS`, and `CONFIG_BROADCAST_TLB_FLUSH`.

## Integration Points
- Embedded into every x86 `mm_struct`, then consumed by context-switch code, TLB flush machinery, vDSO setup, perf RDPMC permission checks, and optional LAM/pkey features.
- `leave_mm()` is part of the CPU-side transition logic for x86 memory contexts.

## Risks
- This structure is central to TLB correctness. Mishandling `tlb_gen`, global ASIDs, or LAM state can create stale translations or inconsistent address tagging behavior.
- Because features are heavily config-gated, field layout and expectations vary significantly across kernel builds.

## Test/Build Signals
- Build signals are the many config-guarded fields and the explicit comment that Xen PV is an exception for `tlb_gen` usage.
- Correct operation is usually validated indirectly through fork/exec/switch_mm behavior, TLB flush tests, and feature-specific LAM/pkey coverage.
