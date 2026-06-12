# Research: sources/linux/arch/powerpc/platforms/cell/spufs/spu_restore.c

## Purpose
- Implements the SPU-side half of the context-restore sequence described by the Cell SPE architecture.
- Runs on the SPU itself, rebuilding local store, registers, special channels, and stopped-status behavior from a saved LSCSA image.

## Important APIs/Data Structures
- Helper routines such as `fetch_regs_from_mem()`, `restore_upper_240kb()`, `restore_decr()`, `restore_fpcr()`, `restore_srr0()`, `restore_event_mask()`, `restore_tag_mask()`, and `restore_complete()`.
- Uses `addr64`, `dma_list`, and `regs_spill` from `spu_utils.h`.
- Rewrites `exit_fini` instruction words at runtime to reconstruct the correct stopped-state pattern.

## Control Flow
- `main()` reads the LSCSA effective address from signal channels, DMA-fetches the register spill area, masks events/tags, rebuilds DMA lists, restores the upper local-store region, syncs/tag waits, restores special registers/channels, then calls `restore_complete()`.
- `restore_complete()` inspects saved `stopped_status` and `stopped_code` fields and patches the tail of the crt0 exit sequence so the final SPU status after restore matches the original application state.

## Dependencies
- Compiled for the SPU target, not the host CPU.
- Depends on SPU intrinsics, CSA layout constants, and `spu_utils.h` helpers shared with save code.
- Tightly coupled with `spu_restore_crt0.S`, which restores all general-purpose registers around this C payload.

## Integration Points
- `spufs/Makefile` compiles and links this with `spu_restore_crt0.S`, converts the result to binary, and embeds it into generated dump headers consumed by `switch.o`.
- `sched.c` ultimately reaches this logic through the host-side `spu_restore()` primitive declared in `spufs.h`.

## Risks
- Self-modifying instruction patching in `restore_complete()` is architecture-specific and brittle if crt0 layout changes.
- The sequence assumes exact CSA offsets and channel semantics; mismatches with host-side save format would corrupt resumed execution.

## Test/Build Signals
- Not a normal kernel object; it is built via the special SPU toolchain pipeline in `spufs/Makefile`.
- Successful generation of `spu_restore_dump.h` and correct host-side restore behavior are the main validation signals.
