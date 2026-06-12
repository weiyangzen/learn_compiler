# Research: sources/linux/sound/pci/echoaudio/layla24.c

## Purpose
This wrapper builds the Echoaudio Layla24 driver. It selects the Echo24 family and enables ASICs, monitor, nominal level controls, super-interleave, digital mode switching, external clocking, ADAT, stereo big-endian support, and MIDI.

## Important APIs/Data Structures
Important definitions are 32 pipe/bus indexes covering 8 analog and 8 digital channels in both directions, firmware indexes for loader, DSP, PCI-card ASIC, and two external ASIC variants, `snd_echo_ids`, and `pcm_hardware_skel`. PCM advertises 8 kHz to 96 kHz but sets `rate_max` to 100000 for Layla24 continuous frequency mode.

## Control Flow
Compilation includes `layla24_dsp.c`, `echoaudio_dsp.c`, `echoaudio_gml.c`, `echoaudio.c`, and `midi.c`. Runtime init loads DSP firmware, loads PCI and external ASIC firmware, initializes line levels, then the common layer exposes PCM, controls, and raw MIDI.

## Dependencies
The wrapper depends on `ea/loader_dsp.fw`, `ea/layla24_dsp.fw`, `ea/layla24_1_asic.fw`, `ea/layla24_2A_asic.fw`, and `ea/layla24_2S_asic.fw`. It depends on GML digital helper code and rawmidi support.

## Integration Points
`layla24_dsp.c` handles continuous sample-rate programming, ADAT/S/PDIF ASIC switching, and clock source selection. `echoaudio_gml.c` supplies shared S/PDIF and auto-mute handling, while `midi.c` adds rawmidi integration.

## Risks
Digital mode changes can require external ASIC swaps, which may sleep and temporarily mute monitor data. ADAT is incompatible with high sample rates, and continuous-rate mode has special frequency-register semantics that must match PCM constraints.

## Test/Build Signals
Build the Layla24 module with all included files. Runtime signals include firmware and dual-ASIC load success, continuous sample-rate behavior up to 100 kHz, ADAT/S/PDIF switching, MIDI rawmidi creation, and 8-channel PCM operation.
