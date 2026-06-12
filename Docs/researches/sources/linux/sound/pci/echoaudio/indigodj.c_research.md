# Research: sources/linux/sound/pci/echoaudio/indigodj.c

## Purpose
This wrapper builds the Echoaudio Indigo DJ driver variant. It is similar to the base Indigo wrapper but exposes four analog output busses for DJ-oriented routing while keeping an output-only topology.

## Important APIs/Data Structures
Important definitions are `ECHOCARD_INDIGO_DJ`, `ECHOCARD_NAME`, virtual mixer and super-interleave feature macros, 8 playback pipe indexes, 4 analog output bus indexes, `card_fw`, `snd_echo_ids`, and the PCM hardware skeleton. PCM supports 32/44.1/48/88.2/96 kHz with 1 to 4 channels.

## Control Flow
Compile-time control defines the card shape, then includes `indigodj_dsp.c`, `echoaudio_dsp.c`, and `echoaudio.c`. The included common code performs PCI probing, firmware loading, PCM setup, and mixer/control registration.

## Dependencies
The wrapper depends on `ea/loader_dsp.fw` and `ea/indigo_dj_dsp.fw`, the Indigo DSP constants from `echoaudio_dsp.h`, and standard ALSA/kernel PCI headers.

## Integration Points
The `indigodj_dsp.c` vmixer implementation writes into the common `comm_page->vmixer` array, while the wrapper's bus count controls how those routes map to ALSA outputs. The card is exposed through the generic Echoaudio PCI module path.

## Risks
This file relies on direct C inclusion and macro-driven topology. The four-output configuration must match firmware expectations; otherwise vmixer indices and channel limits can diverge.

## Test/Build Signals
Successful module compilation under `INDIGO_FAMILY` is the build signal. Runtime validation is firmware load, PCI ID match for subsystem `0x0030`, 4-channel playback, and vmixer state restoration.
