# Research: sources/linux/drivers/media/pci/cx25821/cx25821-alsa.c

## Purpose
Provides a separate ALSA PCM capture module for cx25821 DMA audio, using SRAM channel 8 and the main cx25821 PCI device as the hardware owner.

## Important APIs/data structures
- `struct cx25821_audio_buffer` stores audio bytes-per-line, RISC program memory, vmalloc buffer, scatterlist, and DMA mapping length.
- `struct cx25821_audio_dev` links ALSA card state to `cx25821_dev`, PCI device, IRQ, DMA queue, current substream, and period accounting.
- ALSA callbacks are in `snd_cx25821_pcm_ops`.
- Hardware parameters are fixed to signed 16-bit little-endian, stereo, 48 kHz.
- Module params `enable`, `index`, `id`, and `debug` control ALSA card creation and logging.

## Control flow
The module uses `late_initcall` to find the already-registered `cx25821` PCI driver and iterate its devices. For each, `cx25821_audio_initdev` allocates an ALSA card, requests the shared IRQ with devm, creates one capture PCM, and registers the card. PCM open applies hardware constraints. `hw_params` allocates a vmalloc buffer, builds a scatterlist, maps it for DMA, generates an audio RISC program, and loops its jump instruction. Trigger start configures GPIO, SRAM channel setup, audio length, counters, interrupt masks, and DMA enable bits. The audio IRQ handler acknowledges PCI/audio status, handles opcode/sync errors, updates the period counter on RISC1, and calls `snd_pcm_period_elapsed`. Trigger stop disables audio DMA and masks interrupts.

## Dependencies
Depends on ALSA core/PCM APIs, PCI IRQs, DMA mapping, vmalloc helpers, `cx25821.h`, `cx25821-reg.h`, exported core helpers such as `cx25821_sram_channel_setup_audio`, `cx25821_risc_databuffer_audio`, `cx25821_print_irqbits`, and GPIO direction setup.

## Integration points
Attaches to devices owned by the main `cx25821` driver rather than registering its own PCI driver. It shares the parent IRQ and MMIO register access macros. Module exit finds the same devices and frees `dev->card`.

## Risks
The PCI ID table appears advisory because discovery is by `driver_find` and device iteration. Shared interrupt handling must coexist with the video module's handler. Error paths in `hw_params` can leave partially allocated DMA resources if failures happen after mapping. The audio format is fixed, and period sizing is tightly coupled to the SRAM FIFO size. `driver_find` result is not checked before iteration.

## Test/build signals
Build requires ALSA PCM, DMA SG support, and exported cx25821 core symbols. Runtime signals are ALSA card registration, valid `/proc/asound` PCM capture, period interrupts during capture, no audio RISC opcode/sync warnings, and clean card removal on module exit.
