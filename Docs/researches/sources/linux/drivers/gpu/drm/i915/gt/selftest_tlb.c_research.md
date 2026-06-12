# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_tlb.c

## Purpose
This file tests GT TLB invalidation by proving an active GPU batch observes a remapped PTE only after a full TLB invalidate. It covers system-memory and local-memory objects where available.

## Important APIs/data structures
- `intel_tlb_live_selftests()` is the exported entry point.
- `pte_tlbinv()` is the core per-engine remap/invalidate test.
- `mem_tlbinv()` creates source objects, PPGTT VMAs, contexts, and iterates page-size alignments and invalidate lengths.
- `tlbinv_full()` calls `intel_gt_invalidate_tlb_full()` with a new sequence.
- `create_smem()` and `create_lmem()` provide internal system-memory and contiguous LMEM objects.

## Control flow
The live entry point iterates GTs and runs `invalidate_full` unless the GT is wedged. The test skips pre-Gen8 hardware, then runs `mem_tlbinv()` for system memory and local memory. `pte_tlbinv()` pins a batch and target VMA at a random aligned address, optionally aliases a second VMA onto the same PTE, emits a conditional batch loop that spins while reading the old mapping, rewrites the PTE to point at the second backing store, invokes the supplied TLB invalidate callback, and waits for the batch to complete.

## Dependencies
- i915 GEM internal, LMEM and memory-region helpers, PPGTT, WW context locking, engine contexts, ring commands, GT TLB helpers, and wait utilities.
- Selftest random and flush helpers.
- Gen8+ command support for `MI_CONDITIONAL_BATCH_BUFFER_END` and PTE remapping behavior.

## Integration points
- Directly validates `intel_gt_invalidate_tlb_full()` and TLB sequence handling used after page-table updates.
- Exercises page-size combinations from runtime page-size capabilities, including 64 KiB/2 MiB alignment constraints.
- Tests both system memory and LMEM paths where memory-region support exists.

## Risks
- The test relies on precise PTE aliasing by temporarily copying VMA node placement; incorrect restoration would corrupt VM bookkeeping.
- Large LMEM allocations may fail or be constrained by BAR size, so local-memory coverage can be skipped.
- Hardware-specific page-size and conditional batch semantics make this sensitive to generation behavior.

## Test/build signals
- Build signal: compiles with GT TLB, PPGTT, LMEM, and selftest helpers.
- Runtime success means the sanity same-object case completes, the remapped-object case only completes after full invalidation, and `igt_flush_test()` reports no residual GPU errors.
