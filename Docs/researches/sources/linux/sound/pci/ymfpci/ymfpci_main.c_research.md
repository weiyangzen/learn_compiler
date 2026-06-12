# Research: sources/linux/sound/pci/ymfpci/ymfpci_main.c

## Purpose

`ymfpci_main.c` implements the Yamaha DS-1/DS-1E core driver logic: MMIO access, AC'97 access, DSP firmware loading, DMA control-bank allocation, PCM playback/capture engines, interrupt handling, mixer controls, SPDIF/direct-record controls, hardware timer, proc diagnostics, suspend/resume, and card teardown.

## Important APIs and Data Structures

- MMIO helpers `snd_ymfpci_read*()` and `snd_ymfpci_write*()` access the mapped DSXG register area.
- AC'97 callbacks `snd_ymfpci_codec_read()` and `snd_ymfpci_codec_write()` are registered with an ALSA AC'97 bus.
- Voice management is handled by `voice_alloc()`, `snd_ymfpci_voice_alloc()`, and `snd_ymfpci_voice_free()`.
- PCM constructors exported to `ymfpci.c` include `snd_ymfpci_pcm()`, `snd_ymfpci_pcm2()`, `snd_ymfpci_pcm_spdif()`, and `snd_ymfpci_pcm_4ch()`.
- Mixer and timer exported APIs are `snd_ymfpci_mixer()` and `snd_ymfpci_timer()`.
- Firmware and hardware setup flow through `snd_ymfpci_request_firmware()`, `snd_ymfpci_download_image()`, `snd_ymfpci_memalloc()`, `snd_ymfpci_ac3_init()`, and `snd_ymfpci_create()`.
- PM ops are exported as `snd_ymfpci_pm`.

## Control Flow

`snd_ymfpci_create()` enables PCI, initializes locks/wait queues and device metadata, requests regions, maps the MMIO window, requests the IRQ, resets AC-link, waits for the codec, requests Yamaha DSP/controller firmware, downloads firmware into DSP/control instruction RAM, allocates DMA memory for playback/capture/effect banks and work memory, initializes AC3 effect buffers, creates proc diagnostics, and leaves subdevice creation to the probe layer.

PCM open allocates a small `struct snd_ymfpci_pcm`, sets hardware constraints, records routing flags, and attaches the runtime private data. Playback HW params allocate one or two hardware voices. Prepare initializes hardware banks with DMA addresses, loop sizes, format, pitch delta, low-pass coefficients, route gains, and optional YMF754 44.1 kHz special slot handling. Trigger starts playback by placing bank addresses into the playback control table and stops by clearing them. Capture prepare programs capture bank format/rate registers and bank descriptors; capture trigger toggles the capture map bits.

Interrupt flow reads/acknowledges DSXG interrupt status, flips `active_bank`, dispatches playback voice callbacks, capture callbacks, GPIO/SPDIF state, and timer notifications. Period accounting compares the active bank start pointer against the last position and calls `snd_pcm_period_elapsed()` when enough frames have advanced. `snd_ymfpci_irq_wait()` lets teardown/HW-free wait for in-flight PCI operations.

Mixer setup creates an AC'97 bus with VRA disabled, creates the AC'97 mixer, adds native DSXG controls, SPDIF controls, optional direct-record and rear-sharing controls, and per-substream PCM volume controls that are synchronized into the next playback bank during interrupts.

Suspend saves selected DSXG MMIO and PCI legacy registers, suspends AC'97, mutes outputs, and disables the DSP. Resume resets AC-link, reloads firmware, restores saved registers, resumes AC'97, restores PCI legacy registers, and restarts the mode register if streams were active.

## Dependencies

The file depends on Linux PCI, firmware loading, interrupts, delays, scheduling, MMIO access, mutex/spinlock primitives, and ALSA core/control/info/TLV/timer/AC'97 APIs. Firmware files are declared as `yamaha/ds1_dsp.fw`, `yamaha/ds1_ctrl.fw`, and `yamaha/ds1e_ctrl.fw`. It depends on all register, bank, and state definitions from `ymfpci.h`.

## Integration Points

The probe file calls exported constructors after `snd_ymfpci_create()`. ALSA integrates via PCM ops, AC'97 bus ops, mixer controls, timer hardware callbacks, proc read callback, and PM ops. The PCI core integration is indirect through the caller but this file owns IRQ behavior, MMIO mapping use, firmware lifecycle, and card private free cleanup.

## Risks

Firmware size and device-family selection must be exact; bad firmware blocks hardware initialization. DMA bank allocation relies on hardware-reported bank sizes and 256-byte alignment. Voice allocation/freeing controls DSP start/stop reference counts and can race with interrupts if locks are wrong. Period accounting depends on bank flipping and hardware start pointers. Mixer volume updates are deferred into the next bank and can desynchronize if `update_pcm_vol` handling changes. Suspend/resume must restore both DSP firmware and saved registers in the right order.

## Test and Build Signals

Build signals include successful firmware symbol declarations and exported PM ops resolving from `ymfpci.c`. Runtime signals include firmware request success with expected sizes, mapped MMIO register access, AC'97 mixer creation, functioning primary/SPDIF/rear/capture PCMs, stable interrupt-driven period updates, timer ticks at the advertised 96 kHz base, working SPDIF/direct-record controls, clean HW-free waits, and suspend/resume preserving playback/capture configuration.
