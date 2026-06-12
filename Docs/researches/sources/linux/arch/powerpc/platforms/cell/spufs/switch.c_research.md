# Research: sources/linux/arch/powerpc/platforms/cell/spufs/switch.c

## Purpose
Implements low-level SPU context save, harvest, restore, and context save area initialization for Cell SPUs. It is the core state-transition engine behind `spufs` scheduling and SPU preemption/migration.

## Important APIs/Data Structures
Exports `spu_save()`, `spu_restore()`, `spu_init_csa()`, and `spu_fini_csa()`. The main data structures are `struct spu`, `struct spu_state`, `struct spu_problem`, `struct spu_priv1`, and `struct spu_priv2`, plus LSCSA payloads and channel arrays embedded in the save area.

## Control Flow
`spu_save()` locks the SPU, calls `__do_spu_save()`, and panics on unexpected save failures; the save path is split into quiesce, PPE-side CSA capture, and SPU-assisted local-store capture. `spu_restore()` always harvests first, restores LSCSA, validates restore completion, then rebuilds CSA, channel state, interrupt routing, and user access before releasing the lock.

## Dependencies
Relies on SPU register definitions from `asm/spu*.h`, MMIO helpers such as `in_be32/out_be32`, and local helper blobs from `spu_save_dump.h` and `spu_restore_dump.h`. It also depends on SPU lock fields, context metadata, and SLB/TLB helpers defined elsewhere in the SPU platform code.

## Integration Points
Called by higher-level `spufs` context management when a logical SPU context must be descheduled or resumed on hardware. The initialized CSA layout becomes the contract shared with SPU firmware-side save/restore code and with syscall-facing execution paths in `syscalls.c`.

## Risks
This file is hardware-sequencing sensitive: incorrect ordering around isolate state, DMA queue purge, mailbox state, or interrupt re-enable can corrupt SPU execution state. `spu_save()` returns success even when internal quiesce codes `2` or `6` occurred after harvest, so callers rely on the harvest semantics rather than a strict error surface.

## Test/Build Signals
Built as part of the Cell `spufs` implementation and expected to compile with the SPU architecture headers and save/restore blobs available. There are no local self-tests; practical signal comes from SPU context switching, signal delivery, coredump paths, and suspend/resume behavior working without panics or stuck DMA queues.
