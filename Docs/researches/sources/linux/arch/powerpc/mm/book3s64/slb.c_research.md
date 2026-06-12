# Research: sources/linux/arch/powerpc/mm/book3s64/slb.c

## Purpose
Provides Segment Lookaside Buffer management for 64-bit Book3S hash MMU systems. It restores bolted kernel entries, flushes user entries on context switch, preloads user segments, and handles raw SLB miss faults.

## Important APIs and Data Structures
- Entry points include `slb_flush_and_restore_bolted()`, `switch_slb()`, `slb_initialize()`, `slb_set_size()`, and raw handler `do_slb_fault`.
- Shadow state is tracked in `struct slb_shadow`, PACA fields such as `slb_cache_ptr`, `slb_cache[]`, `slb_kern_bitmap`, `slb_used_bitmap`, and thread-local preload arrays in `struct thread_info`.
- Helpers like `slb_insert_entry()`, `slb_allocate_kernel()`, and `slb_allocate_user()` derive VSIDs, choose segment size, and allocate SLB slots.

## Control Flow
Boot and CPU bring-up call `slb_initialize()`, which computes LLP encodings, invalidates the SLB, and bolts kernel linear-map and stack entries. Runtime context switching uses `switch_slb()` to hard-disable interrupts, invalidate user entries via either cached `slbie` sequences or `slbia`, repopulate PACA MM context, and optionally preload historically useful user ESIDs.

Fault handling enters `do_slb_fault`, classifies the faulting effective address by region, and allocates either kernel or user SLB entries. Kernel faults must avoid touching non-bolted memory, while user faults may access MM context and also feed the preload cache.

## Dependencies
Uses Book3S hash MMU context helpers from `<asm/mmu_context.h>`, PACA/LPPACA state, CPU feature flags, text patching, and low-level `slbmte/slbie/slbia` instructions. It also depends on slice-derived page-size selection via `get_slice_psize()` and region classification macros from internal Book3S headers.

## Integration Points
This code sits on the process-switch and fault path for hash MMU kernels. It integrates with scheduler MM switching, context tracking, the slice allocator, vmalloc updates, and debug dump flows used when diagnosing machine state after failures.

## Risks
The file contains strict rules about what may be touched during kernel SLB faults; violating them can recurse into unrecoverable faults. The SLB cache and bitmap bookkeeping can also drift from hardware state if interrupts or replacement paths are mishandled, so the code uses hard IRQ disabling, barriers, and conservative fallbacks.

## Test and Build Signals
Boot parameters `stress_slb` and `no_slb_preload` expose alternate code paths for testing. The file has debug-only assertions and dump helpers, and its behavior is effectively enabled only on `CONFIG_PPC_BOOK3S_64` hash-MMU builds.
