# Research: sources/linux/sound/pci/au88x0/au88x0_core.c

## Purpose
`au88x0_core.c` is the low-level Vortex engine implementation. It initializes hardware blocks, manages mixer/SRC/FIFO/DMA/ADB routes, handles interrupts, accesses AC97 and SPDIF hardware, translates ALSA formats, and provides the helper surface used by PCM, MIDI, mixer, EQ, A3D, and wavetable code.

## Important APIs/Data Structures
Important structures are `vortex_t`, its `stream_t` DMA entries, fixed and per-stream resource maps, playback/capture mixer slots, and PCM volume state. Core helper groups include mixer helpers (`vortex_mix_setinputvolumebyte`, `vortex_connection_mixin_mix`), SRC helpers (`vortex_src_setupchannel`), DMA helpers (`vortex_adbdma_setbuffers`, `vortex_adbdma_setmode`, `vortex_adbdma_startfifo`), ADB route helpers (`vortex_route`, `vortex_routeLRT`), AC97 callbacks (`vortex_codec_write`, `vortex_codec_read`), and lifecycle functions (`vortex_core_init`, `vortex_core_shutdown`).

## Control Flow
`vortex_core_init` resets the chip, initializes codec, ADB DMA, FIFOs, mixer, SRC, EQ, SPDIF, A3D, and WT blocks, then sets the timer and lock. `vortex_connect_default` allocates fixed mixer resources and connects codec playback/capture, SPDIF, WT, and A3D. PCM `hw_params` calls `vortex_adb_allocroute` to allocate/deallocate DMA, SRC, mixer, and A3D resources and build ADB route chains. The interrupt handler acknowledges error, PCM, timer, and MIDI sources; PCM interrupts shift SG pages and call `snd_pcm_period_elapsed`.

## Dependencies
The file includes `au88x0.h`, `au88x0_a3d.h`, and Linux delay support. It relies on ALSA PCM, AC97, and MPU401 APIs through included driver definitions. It calls static functions made visible by same-translation-unit inclusion patterns for EQ, A3D, WT, and support files.

## Integration Points
`au88x0_pcm.c` uses DMA, route, format, and SRC helpers. `au88x0_mixer.c` uses codec read/write callbacks. `au88x0_mpu401.c` depends on MIDI interrupt dispatch. `au88x0_synth.c`, `au88x0_eq.c`, and `au88x0_a3d.c` depend on resource and route helpers.

## Risks
The code is reverse engineered and contains many magic constants, chip-specific `#ifdef` paths, and comments noting incomplete understanding. Resource exhaustion can leave partial maps cleared without fully unwinding hardware writes. FIFO loops have lifeboat limits but still depend on hardware readiness. WT period handling explicitly ignores a suspect delta calculation. SPDIF and A3D routes are conditionally special-cased.

## Test/Build Signals
Build signals include successful compilation for AU8810/AU8820/AU8830 variants. Runtime signals include card initialization logs, working AC97 mixer creation, playback/capture period interrupts, stable pointer reporting with SG buffers over four periods, MIDI IRQ dispatch, clean shutdown, and no `ResManager`, FIFO, route, codec busy, or unknown IRQ errors.
