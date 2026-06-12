# Research: sources/linux/arch/powerpc/platforms/cell/spufs/hw_ops.c

## Purpose
- Implements the live-hardware backend for `struct spu_context_ops`.
- Provides the same logical operations as `backing_ops.c`, but by reading and writing real SPU MMIO/problem-state registers.

## Important APIs/Data Structures
- Hardware mailbox, signal, NPC/status/runcntl, MFC query, DMA submission, and restart helpers.
- `struct spu_context_ops spu_hw_ops`: runtime vtable installed when a context is bound to a physical `struct spu`.

## Control Flow
- Most methods lock `spu->register_lock`, touch MMIO registers via `in_be32/out_be32/out_be64`, and return simple success/availability results.
- Poll helpers enable class-2 interrupt mask bits when the desired mailbox condition is not already true.
- `spu_hw_runcntl_write()` performs extra privilege setup when isolate mode is requested.
- `spu_hw_send_mfc_command()` writes a packed DMA command into hardware queues and interprets the returned status code as success, retry, or invalid command.

## Dependencies
- Depends on `struct spu` hardware mappings from `<asm/spu.h>` and `<asm/spu_priv1.h>`.
- Uses shared `struct mfc_dma_command` and `struct spu_context` from `spufs.h`.

## Integration Points
- `sched.c` switches `ctx->ops` to `spu_hw_ops` when a context is scheduled onto hardware.
- `file.c`, `run.c`, and `fault.c` access SPU state almost exclusively through this vtable when a context is runnable.
- `spu_base.c` interrupt handlers cooperate with the same register-locking scheme and class-2 interrupt masks.

## Risks
- Live MMIO semantics differ from saved-state emulation; bugs in parity between `hw_ops.c` and `backing_ops.c` can make file behavior state-dependent.
- `spu_hw_restart_dma()` intentionally avoids restarting when a context switch is pending, so missed flag transitions can strand DMA.
- Busy-waiting in `spu_hw_runcntl_stop()` can stall if hardware fails to clear `SPU_STATUS_RUNNING`.

## Test/Build Signals
- Built into `spufs.o`.
- Successful runnable-context operations such as mailbox polling, DMA queue submission, and signal writes depend on this backend functioning correctly.
