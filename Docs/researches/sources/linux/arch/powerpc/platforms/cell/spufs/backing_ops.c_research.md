# Research: sources/linux/arch/powerpc/platforms/cell/spufs/backing_ops.c

## Purpose
- Implements the saved-context backend for `struct spu_context_ops`.
- Lets `spufs` read and mutate an SPU context while it is not bound to physical hardware by operating on the in-memory CSA image.

## Important APIs/Data Structures
- `gen_spu_event()`: synthesizes SPU event bits and channel counts inside `ctx->csa`.
- Backend methods for mailboxes, signal channels, NPC/status/runcntl, MFC queries, and DMA restart.
- `struct spu_context_ops spu_backing_ops`: vtable installed by `context.c` for newly allocated or unbound contexts.

## Control Flow
- Mailbox and signal helpers operate under `ctx->csa.register_lock`, updating saved status words and generating events as if hardware had changed.
- `spu_backing_runcntl_write()` emulates run/stop transitions by editing saved `spu_status_R`.
- `spu_backing_set_mfc_query()` records query mask/type in saved problem-state fields and filters saved tag-status bits.
- Unsupported or incomplete operations such as `spu_backing_send_mfc_command()` mostly return `-EAGAIN`, reflecting limited emulation.

## Dependencies
- Depends on CSA layouts from `<asm/spu_csa.h>` and problem/priv register definitions from `<asm/spu.h>`.
- Uses `spufs.h`’s `struct spu_context` and `struct mfc_dma_command`.

## Integration Points
- `sched.c` switches `ctx->ops` to `spu_backing_ops` when a context is unbound.
- `file.c` attribute files and `run.c` use the same `ctx->ops` abstraction, so most filesystem operations transparently work against saved contexts.
- `fault.c` may call `ctx->ops->restart_dma()` after page-fault recovery even when the context is only represented in memory.

## Risks
- Emulation is intentionally incomplete; proxy DMA command submission is stubbed, so behavior can diverge from live hardware paths.
- Correctness depends on maintaining hardware-like side effects in saved fields, especially mailbox counts and event delivery bits.
- Locking is per-CSA rather than per-device, which is simpler but can hide ordering differences relative to real MMIO.

## Test/Build Signals
- Built directly into `spufs.o` per `spufs/Makefile`.
- Runtime transitions between `spu_hw_ops` and `spu_backing_ops` are observable through `.ctx` debug output in `file.c` when debug mounts are enabled.
