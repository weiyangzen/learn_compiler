# Research: sources/linux/sound/pci/emu10k1/emu10k1.c

## Purpose
This file is the PCI driver front end for EMU10K1/Audigy cards. It defines module parameters, PCI IDs, probe sequencing, optional wavetable synth device creation, power-management callbacks, and PCI driver registration.

## Important APIs/Data Structures
Important data includes module parameter arrays `index`, `id`, `enable`, `extin`, `extout`, `seq_ports`, `max_synth_voices`, `max_buffer_size`, `enable_ir`, and `subsystem`; `snd_emu10k1_ids`; and `emu10k1_driver`. Important functions are `snd_card_emu10k1_probe()`, `snd_emu10k1_suspend()`, and `snd_emu10k1_resume()`.

## Control Flow
Probe enforces the ALSA card slot limit and enable flag, allocates a managed `snd_card` with private `struct snd_emu10k1`, clamps synth buffer size, calls `snd_emu10k1_create()`, then creates PCM devices, mixer, timer, multichannel PCM, optional P16V PCM, MIDI, FX8010, and optionally a sequencer synth device. It fills card identity strings and registers the card. Suspend marks D3hot, cancels EMU1010 work, suspends AC97/EFX/registers/P16V, and shuts down the chip. Resume reinitializes chip hardware, EFX, AC97, registers, optional P16V, and returns the card to D0.

## Dependencies
This file depends on ALSA core/initval APIs, PCI APIs, `<sound/emu10k1.h>`, and many EMU10K1 helper functions implemented in other driver files. Synth integration is gated by `CONFIG_SND_SEQUENCER` and uses `SNDRV_SEQ_DEV_ID_EMU10K1_SYNTH`.

## Integration Points
It is the entry point registered by `module_pci_driver()`. It hands off hardware creation to `emu10k1_main.c`, MIDI to MPU helper paths, PCM/mixer/timer/FX to other module objects, and synth setup to the separate sequencer driver through a `snd_seq_device`.

## Risks
Probe order matters because later devices assume the chip core and memory are initialized. The static `dev` index advances per probe and can skip disabled card slots. PM paths must coordinate with EMU1010 work and optional P16V state to avoid resume inconsistency.

## Test/Build Signals
Build signals include successful compilation with and without sequencer and PM support. Runtime signals include PCI ID matching, card registration, PCM/mixer/MIDI creation, synth device creation when enabled, and suspend/resume without register or firmware loss.
