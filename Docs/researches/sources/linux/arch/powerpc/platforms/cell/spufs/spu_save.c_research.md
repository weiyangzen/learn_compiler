# Research: sources/linux/arch/powerpc/platforms/cell/spufs/spu_save.c

## Purpose
- Implements the SPU-side half of context save.
- Runs on the SPU to capture event masks, tag masks, upper local store, FP/decrementer/SRR0 state, and CSA housekeeping around the register save performed by crt0.

## Important APIs/Data Structures
- Helper routines: `save_event_mask()`, `save_tag_mask()`, `save_upper_240kb()`, `save_fpcr()`, `save_decr()`, `save_srr0()`, `spill_regs_to_mem()`, `enqueue_sync()`, and `save_complete()`.
- Uses `addr64`, `dma_list`, and `regs_spill` from `spu_utils.h`.

## Control Flow
- `main()` reads the LSCSA effective address from signal channels, saves event/tag masks, masks events/tag groups for the save procedure, builds DMA lists, DMA-pushes the upper 240 KiB of local store, captures FPCR/decrementer/SRR0, enqueues a lock-line-clear PUTLLC plus a PUT of `regs_spill`, waits for tag completion/atomic status, and ends with `spu_stop(SPU_SAVE_COMPLETE)`.
- The comments note that save step 1 and the full 128-register spill are delegated to crt0.

## Dependencies
- Compiled for SPU target using SPU intrinsics.
- Depends on CSA field offsets and helper abstractions from `spu_utils.h`.
- Tightly paired with `spu_save_crt0.S`.

## Integration Points
- `spufs/Makefile` builds and embeds this code into generated headers consumed by host-side context-switch logic.
- `sched.c` reaches this code indirectly when `spu_save()` is invoked during unbind or preemption.

## Risks
- Save ordering is architecture-defined; reordering or omitting steps could break atomic reservation cleanup or leave local-store regions stale.
- The code assumes tag group 0 is sufficient for the generated DMA sequence.

## Test/Build Signals
- Built only via the special SPU toolchain path.
- Generation of `spu_save_dump.h` and successful host-side save/restore round-trips are the meaningful signals.
