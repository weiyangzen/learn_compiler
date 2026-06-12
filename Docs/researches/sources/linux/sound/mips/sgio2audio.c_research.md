# Research: sources/linux/sound/mips/sgio2audio.c

## Purpose
This file implements the ALSA platform driver for Silicon Graphics O2 workstation A/V board audio. It controls the MACE audio interface, attaches an AD1843 codec helper, manages three hardware channels through ring buffers, exposes two playback PCMs and one capture PCM, and creates mixer controls.

## Important APIs and Data Structures
The platform driver is registered with `module_platform_driver(sgio2audio_driver)` under the name `sgio2audio`. The central device structure is `struct snd_sgio2audio`, which holds the ALSA card, `struct snd_ad1843` codec wrapper, AD1843 lock, three `struct snd_sgio2audio_chan` channel states, and a coherent hardware ring buffer. Each channel tracks index, substream, byte position, period accounting, and a spinlock.

Important functions include MACE codec callbacks `read_ad1843_reg()` and `write_ad1843_reg()`, mixer callbacks built around `ad1843_get/set_gain()` and recording-source helpers, DMA transfer helpers `snd_sgio2audio_dma_pull_frag()` and `snd_sgio2audio_dma_push_frag()`, channel IRQ handlers, PCM open/prepare/trigger/pointer callbacks, `snd_sgio2audio_new_pcm()`, `snd_sgio2audio_create()`, and platform probe/remove.

## Control Flow
Probe allocates an ALSA card, verifies the MACE audio control register reports a present codec, allocates the driver object and coherent ring buffers, initializes locks/channels, requests six channel/error IRQs, resets the audio interface, writes the ring base address, attaches the AD1843 read/write callbacks, initializes the codec, registers a low-level ALSA device, creates PCMs and mixer controls, and registers the card.

Playback opens map to channel 1 for DAC1 and channel 2 for DAC2; capture opens map to channel 0. Prepare resets software positions and calls AD1843 DAC or ADC setup. Trigger start resets and enables the hardware channel, preloads playback ring data for output streams, and configures interrupt thresholding. Transfer helpers copy between ALSA runtime buffers and the MACE ring format, converting stereo 16-bit samples into or out of the 64-bit channel ring layout. IRQ handlers drain/fill the ring and call `snd_pcm_period_elapsed()` when period accounting crosses a boundary; error IRQs restart the channel.

## Dependencies
The file depends on SGI IP32 MACE definitions, IP32 interrupt numbers, Linux DMA/coherent allocation, platform device APIs, ALSA core/control/PCM APIs, and the AD1843 helper APIs from `<sound/ad1843.h>` implemented by `ad1843.c`.

## Integration Points
Kconfig symbol `SND_SGI_O2` and the MIPS Makefile build this file together with `ad1843.c` into `snd-sgi-o2`. ALSA exposes PCM device 0 with playback and capture, PCM device 1 with a second playback stream, and mixer controls for two PCM outputs, capture level/source, line, CD/line2, and mic playback. Hardware integration occurs through the global `mace` register block and `MACEISA_RINGBUFFERS_SIZE`.

## Risks
The driver assumes S16_BE ALSA data while the AD1843 setup comments note hardware format handling as S16_LE, so byte-order expectations are hardware- and bus-sensitive. Ring copy helpers require counts to be multiples of 32 and use masked byte positions; incorrect period or buffer constraints could corrupt wrapping. IRQs are manually requested/freed, so partial setup failures must unwind correctly. Error IRQ handling restarts DMA without broader stream recovery. Codec register access uses fixed microsecond delays after MACE writes, which can be timing-sensitive.

## Test and Build Signals
Build success requires `sgio2audio.o` linked with `ad1843.o` and SGI IP32 headers. Runtime success is indicated by card registration as `SGI O2 Audio`, present PCM devices `SGI O2 DAC1` and `SGI O2 DAC2`, successful AD1843 initialization, mixer controls changing codec state, and period interrupts during capture/playback. Failure signals include `-ENOENT` when no codec is present, IRQ allocation errors, ring allocation failure, no period elapsed callbacks, or capture/playback pointer stalls.
