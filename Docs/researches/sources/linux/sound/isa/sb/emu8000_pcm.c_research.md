# Research: sources/linux/sound/isa/sb/emu8000_pcm.c

## Purpose
`emu8000_pcm.c` implements a playback-only ALSA PCM device that emulates PCM output using EMU8000 wavetable DRAM and voices. It allocates sample memory, writes PCM frames into EMU8000 DRAM, starts looping voices, and uses a timer to report periods.

## Important APIs/Data Structures
The central runtime state is `struct snd_emu8k_pcm`, holding the EMU8000 pointer, substream, util-memory block, offsets, buffer/period sizes, loop start addresses, pitch, panning, pointer tracking, voice count, DMA-open/running flags, timer, and lock. The exported local factory is `snd_emu8000_pcm_new()`. ALSA operations are implemented by `emu8k_pcm_ops`.

## Control Flow
`open` allocates per-substream state, initializes the timer, and derives hardware limits from EMU8000 DRAM size. `hw_params` allocates a DRAM block large enough for the PCM buffer plus blank loop space. `prepare` computes pitch from sample rate, sets loop starts and panning, opens DRAM channels if needed, clears loop blanks, and programs one or two voices. Copy and silence write sample words into DRAM through EMU8000 write registers, yielding periodically. `trigger START` starts the voices and timer; `STOP` stops voices and deletes the timer. The timer polls voice current address and calls `snd_pcm_period_elapsed()` when enough frames have advanced.

## Dependencies
It depends on `emu8000_local.h`, ALSA PCM APIs, util memory allocation provided by the Emux memory header, scheduler/signal helpers, and low-level EMU8000 DMA/register functions. It also uses `snd_sf_linear_to_log()` for rate-to-pitch conversion.

## Integration Points
`emu8000_synth.c` calls `snd_emu8000_pcm_new()` when EMU8000 DRAM is present. The PCM device is named `Emu8000 PCM`, attached to the parent card, and shares the EMU8000 memory pool with SoundFont samples.

## Risks
The PCM device consumes EMU8000 DRAM and locks voices, so it can conflict with synth playback. Period handling is timer-based rather than IRQ-driven, so timing accuracy depends on jiffies and polling. `hw_free` closes DRAM only if it was opened, but state such as `dram_opened` must remain synchronized. Copy loops can return `-EAGAIN` on pending signals after partial writes.

## Test/Build Signals
Build signal is successful linkage into `snd-emu8000-synth`. Runtime signals include PCM creation only when `mem_size > 0`, successful buffer allocation within DRAM limits, playback pointer movement, regular period elapsed callbacks, and no voice/resource leaks after `hw_free` and device removal.
