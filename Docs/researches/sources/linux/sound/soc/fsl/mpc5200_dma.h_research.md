# Research: sources/linux/sound/soc/fsl/mpc5200_dma.h

## Purpose
`mpc5200_dma.h` defines shared state and exported helpers for MPC5200 PSC audio DMA. It is used by the common DMA platform implementation and the PSC AC97/I2S DAI mode drivers.

## Important APIs/Data Structures
- `struct psc_dma_stream` tracks one playback/capture stream, BestComm task, IRQ, ALSA substream, period indexes/counts, period size, and AC97 slot bits.
- `struct psc_dma` stores device identity, PSC/FIFO register pointers, IRQ, locks, serial interface control value, stream states, slot mask, and underrun/overrun stats.
- `to_psc_dma_stream()` maps an ALSA substream to playback or capture state.
- `mpc5200_audio_dma_create()` and `mpc5200_audio_dma_destroy()` are exported to DAI mode drivers.

## Control Flow
The header has no standalone control flow. DAI probe functions call create to allocate/register the shared DMA platform, stream callbacks update the structures, and remove functions call destroy.

## Dependencies
- Requires MPC52xx PSC and FIFO register types, BestComm task declarations, and ALSA PCM types from including files.
- Assumes playback and capture are represented by one `psc_dma_stream` each.

## Integration Points
- Used by `mpc5200_dma.c`, `mpc5200_psc_ac97.c`, `mpc5200_psc_i2s.c`, and board fabric code that names the resulting DAIs.
- Carries AC97-specific slot state while remaining shared with I2S mode.

## Risks
- The shared struct couples mode-specific AC97 slot state to generic DMA state.
- Callers must not use `to_psc_dma_stream()` before `psc_dma` is initialized and linked to both streams.

## Test/Build Signals
- Build signal is successful compilation of all MPC5200 audio files against the shared declarations.
- Runtime signal is consistent stream state during start/stop and correct cleanup through destroy.
