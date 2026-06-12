# Research: sources/linux/sound/pci/maestro3.c

## Purpose
This file implements the ALSA PCI driver for ESS Maestro3, Allegro, and Canyon3D-2 audio controllers. It binds matching PCI audio devices, loads the ASSP firmware images, programs the on-chip DSP/minisrc engine, exposes one ALSA PCM device with two playback substreams and one capture substream, creates an AC97 mixer, handles hardware-volume events, and saves/restores DSP state across power management transitions.

## Important APIs and Data Structures
The top-level driver entry is `m3_driver`, registered with `module_pci_driver()`, and matched by `snd_m3_ids`. Module parameters `index`, `id`, `enable`, `external_amp`, and `amp_gpio` control card registration and amplifier GPIO behavior.

`struct snd_m3` is the per-card state: ALSA card/PCM/AC97 pointers, PCI device and I/O base, IRQ, register spinlock, firmware blobs, stream table, ASSP list heads, hardware-volume configuration, suspend image, and optional input device or mixer-control references. `struct m3_dma` is the per-substream runtime object: ALSA substream, running/open state, DMA buffer address, period accounting, DSP instance addresses, and the indexes used in ASSP-maintained lists. `struct m3_list` models the fixed-size packed lists inside DSP data memory.

The ALSA PCM callbacks are collected in `snd_m3_playback_ops` and `snd_m3_capture_ops`. They use `snd_m3_pcm_hw_params()`, `snd_m3_pcm_prepare()`, `snd_m3_pcm_trigger()`, and `snd_m3_pcm_pointer()`. AC97 access is implemented by `snd_m3_ac97_read()`, `snd_m3_ac97_write()`, and `snd_m3_mixer()`. Firmware and DSP setup use `snd_m3_assp_init()`, `snd_m3_assp_client_init()`, and the low-level `snd_m3_assp_read()` / `snd_m3_assp_write()` helpers.

## Control Flow
Probe starts at `snd_m3_probe()`, which wraps `__snd_m3_probe()` in `snd_card_free_on_error()`. The inner probe rejects modem-class functions, allocates the ALSA card, chooses a card driver string from the PCI device ID, then calls `snd_m3_create()`.

`snd_m3_create()` enables PCI resources, restricts DMA to 28 bits, initializes quirks, allocates `NR_DSPS` stream slots, requests `ess/maestro3_assp_kernel.fw` and `ess/maestro3_assp_minisrc.fw`, claims I/O regions, initializes the chip, resets AC97, enables the external amplifier, requests the shared IRQ, creates the AC97 mixer, initializes each DSP client instance, creates the ALSA PCM, optionally registers an input device for hardware volume keys, enables interrupts, and releases the ASSP from halt.

PCM open allocates an unused `m3_dma` slot and sets runtime hardware capabilities. Prepare writes host DMA pointers and DSP ring-buffer state, configures playback/capture minisrc parameters, and inserts the instance into the DSP mixer/source/DMA lists if needed. Trigger start/stop toggles `CDATA_INSTANCE_READY`, updates ADC/DAC requests, and manages the ASSP timer. Timer interrupts call `snd_m3_update_ptr()` for running streams and raise `snd_pcm_period_elapsed()` when enough bytes have advanced.

Suspend stops hardware-volume work, suspends AC97, halts the ASSP, and copies code/data DSP memory into `suspend_mem`. Resume reinitializes the chip and AC97, restores DSP memory, resumes AC97, enables interrupts and the amplifier, and returns the ALSA card to D0.

## Dependencies
The file depends on ALSA core, PCM, AC97, initval, and optional rawmidi/input support; Linux PCI, firmware loading, DMA mask, PM, workqueue, vmalloc, and I/O port APIs; and firmware files `ess/maestro3_assp_kernel.fw` and `ess/maestro3_assp_minisrc.fw`. It uses many local register constants and firmware memory-map offsets defined in the same file.

## Integration Points
The PCI layer calls the probe and PM callbacks. ALSA core owns the card, PCM, AC97 mixer, controls, and period notification path. The firmware loader supplies ASSP code images. The interrupt handler bridges hardware timer and hardware-volume interrupts into ALSA PCM updates, AC97 mixer changes, or input events depending on configuration. Quirk tables integrate with `snd_pci_quirk_lookup()` to handle board-specific amplifier GPIO, IrDA, hardware-volume, and HP OmniBook behavior.

## Risks
The driver directly manipulates legacy I/O registers and opaque firmware memory maps, so many failures surface only on real hardware. DSP list packing has no explicit capacity check in `snd_m3_add_list()`, relying on caller allocation and firmware layout assumptions. Hardware pointer recovery reads split high/low words and retries, but stale or wrapped values can still affect period accounting. The AC97 reset flow uses board-specific delays and retries, making regressions likely on old laptop variants. Firmware load failures abort probe; resume depends on successfully allocating `suspend_mem`.

## Test and Build Signals
Build signals include successful compilation of this file under the ALSA PCI configuration that enables the Maestro3 driver and availability of the two declared firmware files. Runtime signals include probe registration, AC97 mixer creation, PCM open/prepare/trigger success, regular timer interrupts with period elapsed callbacks, hardware volume key or mixer updates when quirks enable them, and suspend/resume with restored playback/capture. Useful negative tests are missing firmware, unsupported DMA mask, absent AC97 codec response, and IRQ sharing where `HOST_INT_STATUS` reads `0xff`.
