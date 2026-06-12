# Research: sources/linux/sound/isa/gus/gus_irq.c

## Purpose

`gus_irq.c` implements the shared GF1 interrupt dispatcher. It decodes MIDI, voice, timer, DRAM DMA, and record DMA interrupt sources and forwards each source to handler callbacks installed by the active subsystem.

## Important APIs/Data Structures

- `snd_gus_interrupt()` is the IRQ handler used by plain GF1 board drivers and called by combined IRQ handlers in GUS MAX and InterWave.
- `gus->gf1.interrupt_handler_*` callback pointers receive decoded MIDI, timer, voice, and DMA events.
- `struct snd_gus_voice` provides per-voice wave and volume handlers.
- Under `CONFIG_SND_DEBUG`, interrupt counters are exposed by `snd_gus_irq_profile_init()` through a `gusirq` proc entry.

## Control Flow

The handler reads the GF1 IRQ status port. MIDI input/output bits call the corresponding UART handlers. Voice bits cause a loop over the GF1 voice IRQ register until no more voice events are pending; each active voice receives wave and/or volume callbacks, while inactive voices are stopped defensively. Timer bits call timer callbacks. DMA status is further checked in the DRAM DMA and record DMA control registers before dispatching write/read DMA callbacks.

The handler repeats status processing up to 100 times to drain latched sources and returns whether any source was handled.

## Dependencies

- Depends on GF1 register helpers from the shared GUS library and constants from `<sound/gus.h>`.
- Debug proc reporting depends on ALSA info support and `CONFIG_SND_DEBUG`.
- Board-specific drivers either request this handler directly or call it from a combined WSS/GF1 interrupt handler.

## Integration Points

- `snd_gus_create()` registers this handler for normal GF1 IRQ use.
- `gusmax.c` and `interwave.c` use wrapper interrupt handlers that call `snd_gus_interrupt()` when GF1 status is set.
- `gus_dma.c`, `gus_pcm.c`, `gus_timer.c`, `gus_uart.c`, and `gus_reset.c` install callback handlers consumed here.

## Risks

- The voice loop uses an `already` bitmask to avoid duplicate service; incorrect handling could spin on repeated hardware status.
- Returning `IRQ_NONE` after exceeding the loop limit can hide a storm while leaving sources uncleared.
- Inactive voice IRQs are stopped with indirect control writes; callback state must be initialized before enabling voice IRQs.
- Debug counters are conditional, so code must not rely on them outside debug builds.

## Test/Build Signals

- Build with and without `CONFIG_SND_DEBUG`.
- Playback should generate wave/volume interrupts and period elapsed callbacks without lost voices.
- MIDI, timer, DMA-write, and DMA-read activity should each reach the installed subsystem callback.
- With debug enabled, `/proc/asound/.../gusirq` should show increasing counters for exercised paths.
