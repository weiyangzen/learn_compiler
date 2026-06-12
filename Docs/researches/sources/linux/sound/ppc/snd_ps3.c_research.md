# Research: sources/linux/sound/ppc/snd_ps3.c

## Purpose
This file implements the PS3 ALSA sound driver. It registers on the PS3 system bus, maps audio MMIO and DMA regions through LV1/PS3 platform services, creates a playback-only SPDIF PCM device, programs audio DMA to the serial output FIFO, handles audio interrupts, and exposes IEC958 status controls.

## Important APIs/Data Structures
- Global `the_card` is the single `struct snd_ps3_card_info` instance; the driver assumes one hardware device.
- `snd_ps3_pcm_hw` advertises noninterleaved stereo S16_BE/S24_BE playback at 44.1, 48, 88.2, and 96 kHz.
- `snd_ps3_program_dma()` fills PS3 audio DMA channels for left/right stages with either PCM ring data or a silent null buffer.
- `snd_ps3_interrupt()` handles serial-output buffer-empty and underflow interrupts, reprograms DMA, kicks the engine, and calls `snd_pcm_period_elapsed()`.
- `snd_ps3_driver_probe()` performs platform open, MMIO/DMA/IRQ setup, ALSA card/control/PCM creation, null-buffer allocation, default AV setup, and card registration.

## Control Flow
Module init verifies PS3 LV1 firmware support, clears global card state, initializes `dma_lock`, and registers the system bus driver. Probe opens the hypervisor device, maps GPU/audio MMIO, creates a PS3 DMA region, sets the audio IOID base, allocates an IRQ outlet, creates ALSA controls and PCM, preallocates PCM DMA memory, allocates a null buffer, initializes default AV settings, and registers the card. PCM open unmutes audio and constrains buffer size. Prepare updates AV sample rate/width, may schedule startup silence, and splits the noninterleaved DMA buffer into left/right halves. Trigger start primes silent DMA, waits for a stage, then enters running DMA; stop clears `running` and waits for DMA to quiesce.

## Dependencies
The file depends on ALSA PCM/control/memalloc APIs, PS3 system bus, PS3 AV APIs, LV1 hypervisor calls, PS3 IRQ and DMA region helpers, big-endian MMIO accessors, and register definitions from `snd_ps3_reg.h`.

## Integration Points
`Kconfig` provides `CONFIG_SND_PS3` and `CONFIG_SND_PS3_DEFAULT_START_DELAY`. The driver binds to `PS3_MATCH_ID_SOUND` and advertises `PS3_MODULE_ALIAS_SOUND`. User space sees one PCM named `SPDIF` plus IEC958 mask/default controls. `ps3av_mode_cs_info` is shared with the PS3 AV subsystem for channel status.

## Risks
The global singleton prevents multiple devices and makes probe/remove order important. DMA programming uses 32-bit audio DMA addresses and comments note no support above 4 GiB. Interrupt recovery on underflow injects silence and depends on buffer-empty interrupts resuming normally. The trigger callback returns success for unknown commands instead of `-EINVAL`. The source contains duplicated lines around `runtime` and `snd_ps3_init_avsetting()` declarations, which are build-risk signals in this snapshot.

## Test/Build Signals
Build requires PS3 LV1, PS3 system bus, PS3 AV, and ALSA PCM support. Runtime signals include successful system-bus probe, MMIO/DMA/IRQ setup, ALSA `PS3` card registration, SPDIF playback at all advertised rates/formats, period interrupts without underflow spam, mute/unmute through PS3 AV, valid IEC958 control reads/writes, and clean remove/shutdown resource release.
