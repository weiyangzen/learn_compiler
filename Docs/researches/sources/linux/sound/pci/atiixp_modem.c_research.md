# Research: sources/linux/sound/pci/atiixp_modem.c

## Purpose

`atiixp_modem.c` is the ALSA PCI driver for ATI IXP MC97 modem controllers. It mirrors much of the audio controller structure but targets modem AC97 slots, modem DMA registers, modem-class PCM devices, and modem GPIO handling.

## Important APIs and Data Structures

Core state is `struct atiixp_modem`, with PCI/MMIO, IRQ, AC97 bus/codecs, DMA streams, PCM devices, register lock, codec-detection bits, and open mutex. DMA structures are `struct atiixp_dma_desc`, `struct atiixp_dma_ops`, and `struct atiixp_dma`. Key functions include AC97 read/write helpers, `snd_atiixp_aclink_reset()`, `snd_atiixp_codec_detect()`, DMA packet builders, PCM callbacks, `snd_atiixp_interrupt()`, `snd_atiixp_mixer_new()`, `snd_atiixp_init()`, and probe/PM callbacks.

## Control Flow

Probe creates a managed card, maps BAR0, requests IRQ, resets the AC-link, creates modem AC97 codecs with `AC97_SCAP_SKIP_AUDIO`, creates one modem-class playback/capture PCM, initializes proc diagnostics, starts interrupts, and registers the card. PCM open constrains rates to modem values, enables the selected DMA engine, hw_params builds descriptor rings and writes modem line rates to AC97 codecs, trigger toggles modem send/receive bits, and interrupts drive period elapsed or XRUN stop.

## Dependencies

The file depends on Linux PCI, MMIO, IRQ, delay, PM, mutex, ALSA core/PCM/info, AC97, DMA APIs, and module infrastructure. It supports ATI modem PCI IDs `0x434d` and `0x4378`.

## Integration Points

The driver registers an ALSA modem PCM (`SNDRV_PCM_CLASS_MODEM`), AC97 modem codec bus, proc register dump named `atiixp-modem`, and PCI PM operations. It uses the same controller-family AC-link concepts as `atiixp.c` but with modem register offsets and GPIO special handling for `AC97_GPIO_STATUS`.

## Risks

The code is tightly coupled to modem DMA1 and modem LINE1 AC97 registers. Codec detection depends on interrupts and can fail on quiet or unusual hardware. Only start/stop triggers are accepted, unlike the audio driver's pause/resume handling. The coherent DMA path still assumes 32-bit descriptor addresses. Shared AC-link state with audio functions can be platform-sensitive.

## Test and Build Signals

Build signals include `CONFIG_SND_ATIIXP_MODEM` compilation and ALSA modem API compatibility. Runtime signals include modem card registration, AC97 modem codec discovery, constrained 8000/9600/12000/16000 Hz PCM operation, period interrupts, GPIO writes, proc register output, and clean suspend/resume.
