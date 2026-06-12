# Research: sources/linux/sound/pci/echoaudio/mona.c

## Purpose
This wrapper builds the Echoaudio Mona driver. It selects Echo24-family behavior with monitor, dual ASIC loading, super-interleave, digital I/O, digital input auto-mute, digital mode switching, external clocking, ADAT, and stereo big-endian support.

## Important APIs/Data Structures
Important definitions include 26 pipe/bus indexes covering 6 analog outputs, 4 analog inputs, and 8-channel digital I/O, firmware entries for 56301/56361 DSPs, 48/96 kHz PCI ASIC variants, and external ASIC firmware, `snd_echo_ids`, and `pcm_hardware_skel`. PCM supports 8 kHz to 96 kHz and up to 8 channels.

## Control Flow
The wrapper includes `mona_dsp.c`, `echoaudio_dsp.c`, `echoaudio_gml.c`, and `echoaudio.c`. Runtime initialization loads the correct DSP image, loads PCI and external ASICs, then common Echoaudio code registers PCM and controls.

## Dependencies
It depends on `ea/loader_dsp.fw`, Mona 301/361 DSP firmware, Mona 301/361 48/96 ASIC images, `ea/mona_2_asic.fw`, and GML shared digital helpers. The PCI ID table covers both 56301 and 56361 Mona revisions.

## Integration Points
`mona_dsp.c` handles ASIC switching for high sample rates and external S/PDIF/word/ADAT clocks. `echoaudio_gml.c` adds S/PDIF format, auto-mute, and digital mode coordination. The wrapper's topology controls ALSA mixer and PCM channel exposure.

## Risks
Mona can switch ASIC firmware when changing sample rates or external clocks, including temporarily dropping and restoring locks in the DSP file. ADAT and double-speed modes are mutually constrained, so clock and digital-mode transitions are error-prone.

## Test/Build Signals
Build the Mona module for both DSP generations. Runtime signals include correct firmware choice from `device_id`, dual ASIC load success, 48/96 ASIC switching, ADAT/S/PDIF mode changes, external clock detection, and 8-channel PCM behavior.
