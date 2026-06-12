# Research: sources/linux/sound/pci/echoaudio/mia.c

## Purpose
This wrapper builds the Echoaudio Mia driver. It selects Echo24-family behavior for a no-ASIC card with monitor, nominal levels, vmixer, digital I/O, external S/PDIF clocking, line-out gain, and optional MIDI based on hardware revision.

## Important APIs/Data Structures
Important definitions include `ECHOCARD_MIA`, pipe indexes for 8 playback pipes plus stereo analog/digital inputs, bus indexes for stereo analog/digital I/O, firmware indexes for loader and Mia DSP, `snd_echo_ids`, and `pcm_hardware_skel`. PCM supports 32/44.1/48/88.2/96 kHz bits in the rate mask, though `rate_min` is set to 8000.

## Control Flow
The wrapper includes `mia_dsp.c`, `echoaudio_dsp.c`, `echoaudio.c`, and `midi.c`. `mia_dsp.c` decides whether MIDI is present from the low nibble of the subsystem revision; common code then creates rawmidi only when `has_midi` is true.

## Dependencies
It depends on `ea/loader_dsp.fw` and `ea/mia_dsp.fw`, the no-ASIC path in the common DSP code, rawmidi support, and Echoaudio shared headers. PCI IDs cover Mia revisions `0x0080` and `0x0081`.

## Integration Points
`mia_dsp.c` provides S/PDIF clock/sample-rate control and vmixer helpers. The generic Echoaudio layer uses this wrapper's line-out gain, nominal-level, monitor, MIDI, and vmixer feature macros to expose ALSA controls.

## Risks
MIDI is revision-dependent despite the wrapper defining `ECHOCARD_HAS_MIDI`; runtime code must respect `chip->has_midi`. The PCM rate mask and DSP-supported rates should be checked together because the DSP switch accepts only specific rates.

## Test/Build Signals
Build the Mia module and verify both rawmidi-capable and non-rawmidi revisions at runtime. Other signals include firmware load, S/PDIF clock switching, vmixer routing, nominal level controls, and PCM at supported rates.
