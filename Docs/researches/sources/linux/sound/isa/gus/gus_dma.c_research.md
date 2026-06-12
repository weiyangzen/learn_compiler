# Research: sources/linux/sound/isa/gus/gus_dma.c

## Purpose

`gus_dma.c` implements queued DRAM DMA transfers for the GF1 chip. It services PCM and synthesizer DMA requests, programs ISA DMA and GF1 DMA registers, handles DMA-complete interrupts, and drains pending blocks during close or suspend.

## Important APIs/Data Structures

- `struct snd_gf1_dma_block` entries describe target DRAM address, host buffer address, byte count, command flags, callback, and private data.
- `snd_gf1_dma_init()` and `snd_gf1_dma_done()` manage shared use of the GF1 write-DMA engine.
- `snd_gf1_dma_transfer_block()` queues a PCM or synth block and starts the engine when idle.
- `snd_gf1_dma_suspend()` disables DMA, acknowledges any active request, and completes queued callbacks.
- Internal helpers include `snd_gf1_dma_ack()`, `snd_gf1_dma_program()`, `snd_gf1_dma_next_block()`, and `snd_gf1_dma_interrupt()`.

## Control Flow

Users call `snd_gf1_dma_init()` before queuing blocks. `snd_gf1_dma_transfer_block()` copies the caller's block, appends it to either the PCM or synth queue under `dma_lock`, and if the engine is idle marks `SNDRV_GF1_DMA_TRIGGER` and removes the next block for immediate programming. PCM queue entries have priority over synth entries.

`snd_gf1_dma_program()` acknowledges old GF1 DMA state, configures ISA DMA direction and byte count, translates GF1 DRAM addresses for 8-bit, 16-bit, and enhanced modes, writes GF1 DMA address registers, and enables the GF1 DMA command. On interrupt, `snd_gf1_dma_interrupt()` acknowledges the hardware, invokes the previous block callback, dequeues and programs the next block, or clears trigger state when queues are empty.

## Dependencies

- Uses ISA DMA helpers from `<asm/dma.h>`.
- Uses GF1 register helpers and state in `<sound/gus.h>`.
- Relies on `dma_lock`, `dma_mutex`, and GF1 interrupt handler fields initialized by `snd_gus_create()` and `snd_gf1_set_default_handlers()`.
- PCM code in `gus_pcm.c` is a major caller.

## Integration Points

- Installed as `gus->gf1.interrupt_handler_dma_write` while DMA is active.
- Called by PCM playback to upload periods to GF1 DRAM and by synth code through the shared exported API.
- Suspend/resume and close paths depend on callbacks to unblock waiters and avoid dangling active transfers.

## Risks

- Address translation for 16-bit DMA and non-enhanced GF1 mode is alignment-sensitive; unaligned addresses are rejected only with a debug message and early return.
- Queue manipulation spans spinlocks and callbacks; callbacks must not assume the queue is still locked.
- `dma_shared` reference accounting controls when the hardware handler is restored, so mismatched init/done calls can disable another user.
- Suspend completes queued blocks through callbacks even though data was not transferred, so callers must treat callbacks as completion/cancellation notifications.

## Test/Build Signals

- Build with all GUS board modules to exercise shared-library linking.
- PCM playback should queue multiple blocks and close without the "serious DMA problem" message from `gus_pcm.c`.
- Suspend while playback is active should unblock DMA waiters and leave no queued blocks.
- Debug logs can show programmed GF1 address, buffer, count, and command values.
