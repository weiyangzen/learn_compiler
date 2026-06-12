# Research: sources/linux/sound/pci/via82xx_modem.c

## Purpose

`via82xx_modem.c` is the ALSA PCI modem driver for the VIA VT82xx MC97 modem function. It is derived from the VIA audio driver but narrows the device model to AC'97 modem playback/capture streams, secondary codec probing, modem-class PCM creation, and MC97-specific AC-link enablement.

## Important APIs and Data Structures

- Module parameters are `index`, `id`, `ac97_clock`, and compatibility `enable`.
- `struct via82xx_modem` stores per-card modem state: PCI/card pointers, I/O base, IRQ, interrupt mask, two `struct viadev` DMA endpoints, one PCM pointer, AC'97 bus/codec, codec clock, secondary-codec flag, register lock, and proc entry.
- `struct viadev` tracks one modem DMA engine, including register offset, direction, substream, descriptor table, index table, buffer sizes, running state, and pointer recovery state.
- `snd_via82xx_mixer_new()` creates an AC'97 bus with `AC97_SCAP_SKIP_AUDIO` and selects `ac97.num` from detected secondary codec state.
- `snd_via686_pcm_new()` creates one modem-class duplex PCM using `SNDRV_PCM_CLASS_MODEM`.
- PCI entry points are `snd_via82xx_probe()`, `__snd_via82xx_probe()`, `snd_via82xx_create()`, and `via82xx_modem_driver`.

## Control Flow

Probe creates an ALSA card for PCI vendor VIA device `0x3068`, labels it as `VIA82XX-MODEM`, and calls `snd_via82xx_create()`. Creation enables PCI, requests I/O regions, installs the shared interrupt handler, records the IRQ in `card->sync_irq`, sets `card->private_free`, applies a valid `ac97_clock`, initializes MC97/AC-link state, and sets PCI bus mastering.

`snd_via82xx_chip_init()` enables the MC97 controller, initializes AC-link if the codec is not ready, waits for primary codec readiness, checks the AC'97 command register, probes for a secondary codec by issuing secondary read commands, and disables GPI interrupts. Mixer creation then builds the AC'97 modem mixer/bus around the detected codec number.

Runtime PCM flow mirrors the VIA audio path but with modem constraints. Open applies allowed modem rates `{8000, 9600, 12000, 16000}`, requires integer periods, and associates the substream with a `viadev`. HW params allocate and populate scatter-gather descriptors. Prepare writes the table pointer. Trigger starts/stops/pauses the modem DMA engine. The interrupt handler acknowledges modem read/write FLAG/EOL events and reports elapsed PCM periods. Pointer callbacks compute a linear position from SGD table state.

Suspend resets both modem channels and suspends AC'97. Resume reinitializes MC97/AC-link, resumes AC'97, resets channels, and restores D0 state. Free resets channels during card teardown.

## Dependencies

The file depends on Linux PCI, I/O port access, interrupts, delays, module support, and ALSA core PCM/info APIs. It uses ALSA AC'97 codec support, DMA buffer helpers, and modem PCM class metadata. Hardware dependencies include VIA MC97 control bits, AC-link status/control registers, AC'97 command/status bits, and VIA SGD modem channel registers at `MO` and `MI`.

## Integration Points

The driver registers with the PCI core through `module_pci_driver()`. It exposes one ALSA modem-class PCM, an AC'97 modem codec/mixer, a read-only `via82xx` proc register dump, device PM callbacks, and PCI driver data pointing at the `snd_card`.

## Risks

Secondary codec detection relies on timing-sensitive AC'97 command polling. The modem path shares many register definitions with the audio controller, so incorrect interrupt masks or channel offsets can acknowledge unrelated status. PCM rate constraints are narrow and must match modem codec capabilities. Descriptor table and pointer recovery logic must stay consistent with the VIA SGD hardware to avoid underruns or bad period notifications. Card indexing defaults exclude the first card, which affects multi-card enumeration.

## Test and Build Signals

Build signals include successful compilation with PCI, ALSA AC'97, and `CONFIG_SND_VIA82XX_MODEM`. Runtime signals include probe of VIA `0x3068`, MC97 enablement, AC'97 modem mixer creation, a modem-class duplex PCM with expected sample-rate constraints, correct interrupt-driven period progression, clean suspend/resume, and no stale IRQ activity after detach/free.
