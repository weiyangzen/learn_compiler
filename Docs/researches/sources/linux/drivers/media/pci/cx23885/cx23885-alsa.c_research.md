# Research: sources/linux/drivers/media/pci/cx23885/cx23885-alsa.c

## Purpose
Provides ALSA PCM capture support for cx23885 analog audio using an SRAM channel, scatter-gather DMA, and a looping RISC program.

## Important APIs/Data Structures
Exports `cx23885_audio_irq`, `cx23885_audio_register`, and `cx23885_audio_unregister`. Internal APIs include DMA allocation/mapping helpers, `cx23885_start_audio_dma`, `cx23885_stop_audio_dma`, ALSA PCM callbacks, and `snd_cx23885_pcm`. Key data includes `struct cx23885_audio_dev`, `struct cx23885_audio_buffer`, `struct snd_pcm_hardware`, and SRAM channel `SRAM_CH07`.

## Control Flow
PCM open sets hardware constraints for 48 kHz stereo S16_LE capture and FIFO-derived period size. Hardware params allocate vmalloc memory, create an SG list, map it for DMA, and build a RISC data buffer with an IRQ-generating loop. Trigger start configures SRAM/FIFO/audio interrupt masks and starts DMA; trigger stop disables them. Audio IRQ acknowledges status, handles opcode/sync errors, updates the hardware count, and notifies ALSA period elapsed.

## Dependencies
Depends on cx23885 core register/SRAM/RISC helpers, ALSA core and PCM APIs, PCI DMA mapping, vmalloc, scatterlist, and interrupt masks.

## Integration Points
Registered from the cx23885 device setup when analog audio is enabled and SRAM channel configuration exists. IRQ handling is called from the main cx23885 interrupt path.

## Risks
`cx23885_audio_unregister` assumes `dev->audio_dev` and `chip->card` are valid. DMA buffer lifecycle is sensitive to repeated hw_params/hw_free calls. Correct audio quality depends on exactly four SRAM FIFO lines, reflected in period constraints.

## Test/Build Signals
Build requires `SND_PCM` selected by Kconfig. Runtime signals include ALSA card registration, successful PCM open/read/mmap, period interrupts, no RISC opcode errors, and clean unregister.
