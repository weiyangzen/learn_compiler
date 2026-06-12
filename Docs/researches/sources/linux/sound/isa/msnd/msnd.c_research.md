# Research: sources/linux/sound/isa/msnd/msnd.c

## Purpose
`msnd.c` is the shared ALSA support layer for Turtle Beach MultiSound cards. It implements DSP mailbox writes, shared-memory queue setup, interrupt reference control, playback/capture PCM operations, and the `snd_msnd_pcm()` device factory used by the board-specific MSND driver.

## Important APIs/Data Structures
The file operates on `struct snd_msnd` from `msnd.h`, especially `io`, `mappedbase`, `DAPQ`, `DARQ`, `DSPQ`, PCM substream pointers, period counters, and flag bits such as `F_WRITING` and `F_READING`. Exported APIs include `snd_msnd_init_queue()`, `snd_msnd_send_dsp_cmd()`, `snd_msnd_send_word()`, `snd_msnd_upload_host()`, `snd_msnd_enable_irq()`, `snd_msnd_disable_irq()`, `snd_msnd_force_irq()`, `snd_msnd_dsp_halt()`, `snd_msnd_DAPQ()`, `snd_msnd_DARQ()`, and `snd_msnd_pcm()`. PCM hardware descriptors advertise interleaved, MMAP I/O-memory playback and capture at 8-48 kHz, 1-2 channels, U8 or S16_LE.

## Control Flow
DSP commands are serialized by waiting for host command or transmit-ready status, then writing HP registers. IRQ enable and disable use a reference count around lower-level register changes and reset `DSPQ` when enabling. Playback `open` enables IRQs and maps runtime DMA to the card SRAM; `hw_params` stores format/rate/channel values in the queue descriptors; `prepare` resets the three-bank play queue; `trigger START` marks writing and submits banks through `snd_msnd_DAPQ()`. Capture mirrors this with the record queue, `HDEX_RECORD_START/STOP`, and `snd_msnd_DARQ()` from the interrupt path. `snd_msnd_dsp_halt()` stops active read/write streams and optionally clears file mode bits.

## Dependencies
The code depends on Linux I/O accessors, spinlock guards, scheduling helpers, ALSA core/PCM APIs, and MSND register/queue constants from `msnd.h`. It expects board setup code to map `mappedbase`, initialize queue pointers, set `type`, and install the interrupt handler.

## Integration Points
`msnd_pinnacle.c` calls the exported queue, command, and PCM registration helpers. `msnd_pinnacle_mixer.c` calls the command helpers to send mixer auxiliary requests. ALSA runtime calls the local `snd_pcm_ops`, while the board-specific interrupt handler updates `playDMAPos` and `captureDMAPos` before `pointer()` reports positions.

## Risks
The queues are SRAM structures shared with a Motorola DSP, so stale head/tail values or period counts can desynchronize playback. IRQ reference accounting can go negative and still attempts a hardware disable. Some write-flush behavior is timing based and uses scheduled delays rather than a direct completion. The static `play_banks_submitted` in `snd_msnd_DAPQ()` is shared across calls and assumes only one active MSND playback context.

## Test/Build Signals
Build coverage comes through the MSND objects that include this file in their module. Runtime signals include successful firmware upload by the board driver, `snd_msnd_pcm()` creating an `MSNDPINNACLE` PCM named `Hurricane`, period interrupts reaching `snd_pcm_period_elapsed()`, and lack of DSP command timeout logs.
