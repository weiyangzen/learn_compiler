# Research: sources/linux/sound/soc/amd/vangogh/acp5x-pcm-dma.c

## Purpose

`acp5x-pcm-dma.c` implements the Vangogh ACP5x PCM DMA component for SP and HS I2S playback/capture. It configures ACP PTEs, ring/FIFO windows, period interrupts, PCM buffers, pointer reporting, and resume restoration for active streams.

## Important APIs/Data Structures

- `DRV_NAME` is `acp5x_i2s_dma`.
- `acp5x_pcm_hardware_playback` and `acp5x_pcm_hardware_capture` define two-channel 8 kHz to 96 kHz PCM constraints.
- `i2s_irq_handler()` clears SP/HS TX/RX threshold bits and calls `snd_pcm_period_elapsed()`.
- `config_acp5x_dma()` writes PTEs, ring buffer addresses, DMA size, FIFO address/size, and external interrupt masks.
- Component callbacks implement `open`, `close`, `hw_params`, `pointer`, and `pcm_new`.
- PM callbacks disable/re-enable external interrupts and restore active DMA programming.

## Control Flow

Probe reads IRQ flags from parent platform data, maps ACP MMIO, registers the PCM component, requests the IRQ, and enables runtime PM. Open allocates `struct i2s_stream_instance`, applies hardware constraints, and stores ACP base. `hw_params` reads `acp5x_platform_info` from the card to select SP or HS instance, stores the substream pointer in `i2s_dev_data`, computes page count, and programs DMA. The IRQ handler maps each threshold bit to the stored SP/HS playback/capture substream. Resume rebuilds DMA for all active stream pointers, restores resolution and optional TDM format for each SP/HS direction, and enables external interrupts.

## Dependencies

The file depends on `acp5x.h` for register constants, stream/device structures, MMIO helpers, byte-count helper, and buffer geometry. It uses ALSA SoC component/PCM APIs, platform resources, IRQ handling, and runtime PM.

## Integration Points

`pci-acp5x.c` creates `acp5x_i2s_dma` with memory and IRQ resources. `acp5x-i2s.c` programs DAI-side format/trigger state using the same runtime private data. `acp5x-mach.c` supplies SP/HS instance selection for headset and speaker links.

## Risks

Correct stream pointer routing depends on machine startup setting `play_i2s_instance`/`cap_i2s_instance`; missing `pinfo` fails hw_params. The IRQ handler services shared threshold bits and assumes stored substream pointers are current. Resume code has separate SP/HS paths and can restore the wrong format if global TDM state changed between streams.

## Test/Build Signals

Build signals include platform alias `acp5x_i2s_dma` and component callback registration. Runtime signals are successful shared IRQ request, SP/HS playback or capture hw_params, threshold interrupts producing period elapsed calls, pointer movement from ACP linear counters, and clean suspend/resume while streams are open.
