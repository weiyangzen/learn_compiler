# Research: sources/linux/sound/arm/aaci.c

## Purpose
`aaci.c` is the ALSA driver for the ARM PrimeCell PL041 Advanced Audio CODEC Interface. It manages an AMBA AC97 controller, creates an ALSA card and PCM device, probes an AC97 codec, and transfers audio with programmed I/O through FIFO interrupts.

## Important APIs/Data Structures
- `aaci_driver` is the AMBA driver with probe/remove and simple PM ops.
- `aaci_ac97_write()` and `aaci_ac97_read()` implement `snd_ac97_bus_ops`.
- `aaci_fifo_irq()` and `aaci_irq()` service FIFO, overrun, underrun, and timeout interrupts.
- `aaci_playback_ops` and `aaci_capture_ops` define ALSA PCM callbacks.
- `aaci_hw_info` sets 16-bit little-endian interleaved PCM constraints.
- `ac97_defs[]` describes AC97 slot assignments for playback, PCM input, and mic input.
- `aaci_probe_ac97()`, `aaci_init_card()`, `aaci_init_pcm()`, and `aaci_size_fifo()` build the card and hardware state.

## Control Flow
Probe requests AMBA regions, allocates the sound card, maps registers, initializes playback/capture runtime structures on channel 0, disables channel interrupts, clears pending interrupts, enables the AACI main control register, probes the AC97 bus/codec, sizes the FIFO, creates PCM streams, and registers the card.

PCM open installs runtime constraints from the AC97 PCM capabilities and lazily requests the shared IRQ on first user. Hardware params open the AC97 PCM slots, program channel slot masks, and compute FIFO transfer size. Prepare records buffer pointers and period size. Trigger start enables FIFO interrupts and channel control; trigger stop disables them. The IRQ handler copies 16-byte batches between FIFO and runtime DMA area using ARM load/store multiple instructions and calls `snd_pcm_period_elapsed()` when a period is consumed.

## Dependencies
- AMBA bus, MMIO, IRQ, and ARM execution environment.
- ALSA core, PCM, AC97 codec/bus helpers, and managed PCM buffers.
- Register and runtime definitions from `aaci.h`.

## Integration Points
- Registers as `aaci-pl041` for AMBA ID `0x00041041`.
- Uses AC97 mixer and PCM assignment to expose codec controls and slot-based streams.
- PM callbacks currently only change ALSA power state; the file undefines `CONFIG_PM` internally for incomplete deeper PM support.

## Risks
- Audio data movement is PIO in hard IRQ context, so latency and FIFO depth are critical.
- Six-channel playback uses non-standard channel ordering noted in comments.
- IRQ is shared between playback/capture and requested only while streams are open; user accounting must remain balanced.
- PM support is intentionally limited.

## Test/Build Signals
- Build requires `CONFIG_SND_ARMAACI` and `ARM_AMBA`.
- Probe logs card long name and FIFO depth on success.
- Runtime tests should cover AC97 register access, playback/capture interrupts, underrun/overrun logs, 2/4/6 channel constraints, and double-rate playback rules.
