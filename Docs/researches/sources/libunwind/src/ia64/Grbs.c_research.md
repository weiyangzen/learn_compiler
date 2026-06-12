# Research: sources/libunwind/src/ia64/Grbs.c

## Purpose
- This file manages the IA-64 register backing store (RBS) as libunwind sees it while traversing frames, including discontinuities caused by signal stacks and backing-store switches.
- It provides the backend logic needed to locate stacked registers and to reconstruct a dirty register partition during resume.

## Important APIs/Data Structures
- Key entry points are `rbs_switch()`, `rbs_find_stacked()`, and `rbs_cover_and_flush()`; under debug builds it also exposes `ia64_strloc()` for readable location formatting.
- The important state lives in the cursor's ring of `rbs_area[]` records, each tracking an RBS segment end, size, and the location of its associated RNaT word.

## Control Flow
- `rbs_switch()` records a new outer backing-store region when a frame saves `bsp`, `bspstore`, and `rnat`, updating the cursor's ring buffer and current `bsp` view.
- `rbs_find_stacked()` walks backward through tracked RBS regions to locate the memory or NaT slot corresponding to a logical stacked register index.
- `rbs_cover_and_flush()` simulates the effect of covering and flushing stacked registers: it computes how many registers must be materialized, copies them into a dirty partition buffer, and synthesizes a matching dirty RNaT word for resume.

## Dependencies
- The file depends on IA-64 RSE helpers such as `rse_num_regs()`, `rse_skip_regs()`, RNaT-slot predicates, and the backend `ia64_get()` accessor.
- It also depends on the cursor being initialized with at least one valid RBS area by `common_init()` in `init.h`.

## Integration Points
- Stepping uses these helpers whenever unwind state indicates a frame may have switched the register backing store or when stacked registers must be located across discontiguous areas.
- Resume uses `rbs_cover_and_flush()` to rebuild the dirty partition and choose the right `bspstore` / `rnat` values before `ia64_install_cursor` restores execution.

## Risks
- RBS handling is inherently tricky because the logical register sequence may not be contiguous in memory, and signal frames can store relevant state outside the normal stack.
- Errors here manifest as wrong stacked-register values or malformed dirty partitions, both of which can quietly corrupt unwinding or resumption.

## Test/Build Signals
- A useful runtime signal is that stacked-register lookups continue to work across signal-handler boundaries and alternate stacks.
- There are no standalone tests in the file; real confidence comes from successful stepping and resuming through IA-64 frames that exercise the RSE.
