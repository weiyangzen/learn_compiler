# Research: sources/linux/sound/mips/hal2.c

## Purpose
This file implements the ALSA platform driver for the SGI HAL2 audio system used by Indy and Indigo2-class machines. It manages HAL2 indirect registers, HPC3 PBUS DMA channels, PCM playback/capture, mixer controls, interrupt handling, hardware detection, and ALSA card registration.

## Important APIs and Data Structures
The driver is registered through `module_platform_driver(hal2_driver)` with platform name `sgihal2`. Important internal structures are `struct snd_hal2`, `struct hal2_codec`, `struct hal2_pbus`, and `struct hal2_desc`. `struct snd_hal2` owns the ALSA card, memory-mapped HAL2 register windows, and separate DAC/ADC codec state. `struct hal2_codec` tracks indirect PCM state, DMA buffer, descriptor ring, PBUS channel, channel count, sample rate, and Bresenham clock values.

Important callbacks include ALSA PCM ops for playback and capture, mixer callbacks `hal2_gain_info/get/put`, IRQ handler `hal2_interrupt()`, and platform probe/remove functions. Register helpers such as `hal2_i_read32()`, `hal2_i_write16()`, `hal2_i_write32()`, `hal2_i_setbit16()`, and `hal2_i_clearbit16()` encapsulate HAL2 indirect register access.

## Control Flow
Probe allocates an ALSA card, creates the HAL2 low-level object, detects the chip, initializes PBUS channels, programs HPC3 DMA timing, creates PCM and mixer devices, fills card identity strings, registers the card, and stores it as platform data.

PCM open allocates noncoherent DMA buffers and descriptor rings for DAC or ADC. Prepare computes the closest HAL2 sample-rate clock from 44.1 kHz or 48 kHz masters, resets ALSA indirect transfer state, records the substream, and programs HAL2/PBUS for playback or capture. Trigger start writes the descriptor DMA pointer, activates PBUS DMA, and enables the HAL2 codec DMA port; stop disables PBUS activity. Pointer and ack callbacks use `snd_pcm_indirect_*` helpers and explicit DMA synchronization to copy between ALSA runtime buffers and hardware buffers.

The shared HPC DMA interrupt handler checks playback and capture PBUS interrupt bits and calls `snd_pcm_period_elapsed()` for active streams. Mixer controls read/write DAC output attenuation/mute and ADC input gain through HAL2 `H2I_DAC_C2` and `H2I_ADC_C2` indirect registers.

## Dependencies
The driver depends on SGI IP22/HPC3 platform definitions (`hpc3c0`, PBUS DMA registers, `SGI_HPCDMA_IRQ`), Linux DMA mapping APIs, platform driver infrastructure, ALSA core/PCM/control APIs, and HAL2 register definitions in `hal2.h`.

## Integration Points
The Kconfig symbol `SND_SGI_HAL2` and MIPS Makefile build this file into `snd-sgi-hal2`. The platform bus must provide a `sgihal2` device. ALSA exposes one PCM device with one playback and one capture stream plus headphone playback and mic capture mixer controls.

## Risks
The code programs raw HPC3 and HAL2 registers with little abstraction, including a hard-coded PBUS DMA configuration that intentionally differs from the specification. Noncoherent DMA requires correct sync calls in transfer callbacks. Descriptor-ring setup must keep the circular `pnext` values and `HPCDMA_XIE` period interrupt bits correct. Error paths after `hal2_detect()` failure currently need careful resource handling because IRQ allocation happens before detection. The indirect register wait macro spins until not busy, so stuck hardware can hang.

## Test and Build Signals
Build success requires SGI IP22/HPC3 headers and `hal2.h`. Runtime success is indicated by an `SGI HAL2 revision` log, successful ALSA card registration, visible `SGI HAL2` PCM, working S16_BE stereo playback/capture from 8 kHz to 48 kHz, and functional mixer volume changes. Failure signals include inability to request `SGI_HPCDMA_IRQ`, `-ENODEV` from revision/audio-present checks, missing period interrupts, stale DMA buffer audio, or no pointer movement.
