# Research: sources/linux/sound/pci/cmipci.c

## Purpose

`cmipci.c` is a complete ALSA PCI driver for C-Media CMI8338/CMI8738-family PCI audio devices. It handles PCI probing, hardware reset and capability detection, PCM playback/capture, second DAC and multichannel playback, IEC958/SPDIF and AC3 modes, mixer controls, MPU-401 MIDI, optional OPL3/FM, optional gameport support, interrupts, proc diagnostics, and suspend/resume register save/restore.

## Important APIs and Data Structures

- Module parameters configure card index/id/enable state, MPU and FM ports, software AC3, and joystick port.
- `struct cmipci` is the driver-private card object. It stores PCI/card identity, I/O base, IRQ, current control register shadow, PCM devices, chip capabilities, SPDIF state, mixer control pointers, two hardware channel records, rawmidi/gameport handles, register lock, open mutex, and suspend state.
- `struct cmipci_pcm` describes one hardware channel: ALSA substream, running flag, format bits, DAC/ADC role, DMA buffer parameters, hardware channel number, and a silencing flag.
- Register access helpers (`snd_cmipci_read/write`, word/byte variants, and bit set/clear helpers) centralize I/O-port access.
- ALSA-facing objects include several `snd_pcm_ops` tables, `snd_pcm_hardware` descriptions, `snd_kcontrol_new` mixer/SPDIF controls, and the PCI driver table.

## Control Flow

The PCI entry point is `snd_cmipci_probe`. It allocates a managed ALSA card, chooses a driver name from the PCI device ID, calls `snd_cmipci_create`, registers the card, and stores the card in PCI drvdata.

`snd_cmipci_create` enables the PCI device, requests regions and IRQ, initializes locks and channel defaults, detects chip version/capabilities with `query_chip`, resets the hardware, enables bus mastering, configures model-specific bits, initializes MIDI/FM resources when requested, creates proc diagnostics, creates PCM devices, creates mixer controls, and optionally registers a gameport.

PCM open paths reserve hardware channels through `open_device_check`, set hardware constraints, and configure chip-version-specific rates. Prepare paths program buffer address, buffer/period counts, channel role, sample rate, sample format, multichannel routing, and SPDIF/AC3 state. Trigger paths enable, stop, pause, or resume the hardware channel by updating interrupt enables and the function-control register shadow. Pointer reads convert the hardware remaining count into ALSA frames and returns XRUN on invalid counters.

The interrupt handler first checks the global interrupt bit for shared IRQ fast exit, acknowledges channel interrupts by toggling hold/clear bits, forwards UART interrupts to the MPU-401 helper, and calls `snd_pcm_period_elapsed` for running channels with pending channel interrupts.

Suspend saves selected registers and mixer bytes, disables interrupts, and moves the card to D3hot. Resume resets channels and mixer state, restores saved registers and mixers, and returns to D0.

## Dependencies

This file depends on ALSA core, PCM, control, rawmidi/MPU-401, OPL3, proc, and PCI facilities through its includes. It uses Linux I/O-port primitives (`inb/inw/inl`, `outb/outw/outl`), spinlocks, mutexes, managed PCI resources, devm IRQs, and optional gameport support guarded by `SUPPORT_JOYSTICK`.

## Integration Points

The driver integrates with the PCI core through `snd_cmipci_ids`, `MODULE_DEVICE_TABLE`, and `module_pci_driver`. ALSA integration is broad: PCM devices expose DAC/ADC, second DAC, and IEC958 streams; mixer controls expose native C-Media and SB-style controls; rawmidi is registered through `snd_mpu401_uart_new`; FM synthesis uses OPL3 helpers; proc exposes a `cmipci` register dump.

## Risks

- Channel A/B sharing is complex. `open_device_check`, second-DAC playback, SPDIF playback, SPDIF capture, and multichannel playback all compete for two hardware channels and must maintain `opened[]` and `is_dac` correctly.
- SPDIF and AC3 setup toggles mixer controls and low-level format bits; a failed or interrupted prepare/free path can leave mixer state inactive or hardware flags stale.
- The `snd_cmipci_silence_hack` intentionally rewrites DMA registers and starts a tiny playback burst after stop, which is hardware-specific and timing-sensitive.
- Chip-version detection drives rates, multichannel capability, AC3 strategy, and control visibility. Misdetected models can expose unsupported formats or hide working features.
- Register access is protected inconsistently by design: many bit helpers are called while the caller holds `reg_lock`, but the helpers themselves do not lock.

## Test and Build Signals

There are no in-file unit tests. Build signals include successful compilation as a PCI ALSA module, valid `MODULE_DEVICE_TABLE(pci, snd_cmipci_ids)`, and the `cmipci_driver` registered through `module_pci_driver`. Runtime signals include card registration, successful IRQ allocation, created PCM/mixer/MIDI/FM/gameport devices, stable PCM period interrupts, valid proc register dumps, and clean suspend/resume restore of saved registers.
