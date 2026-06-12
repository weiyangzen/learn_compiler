# Research: sources/linux/sound/soc/renesas/rcar/msiof.c

## Purpose
`msiof.c` is a separate R-Car Gen4 MSIOF I2S audio platform driver. It uses the SPI-oriented MSIOF block as a clock/frame consumer I2S endpoint with DMAEngine-backed playback and capture.

## Important APIs/Data Structures
- `struct msiof_priv` stores device state, active substreams, reset control, lock, MMIO base/physical address, error counters, and format flags.
- `msiof_component_driver` implements ASoC component open/close/pointer/pcm_new/trigger/hw_params.
- `msiof_dai_driver` exposes a stereo DAI supporting 8 kHz to 192 kHz and S16/S32 formats.
- `msiof_dai_set_fmt()` accepts consumer clock/frame mode with I2S or left-justified data.
- `msiof_interrupt()` records FIFO sync/overflow/underflow errors.
- `msiof_probe()` maps resources, asserts reset, requests IRQ, enables runtime PM, and registers the component/DAI.

## Control Flow
Probe verifies the node is used as sound through graph ports, maps MMIO, gets IRQ and reset, asserts reset, registers the IRQ handler, stores private data, and registers an ASoC component. Open requests a `"rx"` or `"tx"` DMA channel and opens DMAEngine PCM. Hw_params converts PCM params to DMA slave config and sets FIFO addresses. Trigger start deasserts reset if this is the first active stream, starts DMA, programs both TX and RX mode registers together, enables DMA/error interrupts for the stream direction, clears status, and enables TXE or RXE. Trigger stop disables interrupts and TXE/RXE, stops DMA, reports accumulated non-initial errors, and reasserts reset when no streams remain.

## Dependencies
The driver depends on Linux platform, OF graph, OF DMA, reset controller, PM runtime, `spi/sh_msiof.h` register definitions, DMAEngine PCM, and ASoC APIs. It does not use the `rsnd_mod` framework from the other R-Car sound files.

## Integration Points
It registers as platform driver `"msiof-pcm-audio"` compatible with `"renesas,rcar-gen4-msiof"`. Sound-card graph bindings connect it as a CPU DAI. DMA channel names are `"rx"` and `"tx"`. Reset control is used instead of MSIOF FIFO reset bits to avoid hardware issues while SYNC is asserted.

## Risks
Provider clock/frame mode is intentionally unsupported. S24 is unsupported because DMA/MSIOF cannot shift 24-bit data into the hardware's expected left-justified signal layout. Register programming while external clock/SYNC is active can cause unavoidable FSERR, and the first FSERR is ignored. R/L capture can be inverted depending on when the external codec starts clock/SYNC. Error IRQs count but do not stop streams because `snd_pcm_stop_xrun()` calls are commented out.

## Test/Build Signals
Build should validate `spi/sh_msiof.h` symbols, DMAEngine PCM helpers, and reset APIs. Runtime tests should cover I2S and left-justified formats, reject provider clock modes and inverted clock formats, verify S16/S32 stereo DMA playback/capture, inspect FSERR/FOVF/FUDF warning counts on stop, and confirm reset assertion/deassertion around simultaneous playback/capture.
