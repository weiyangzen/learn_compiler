# Research: sources/linux/sound/pci/echoaudio/indigo.c

## Purpose
This wrapper builds the base Echoaudio Indigo card driver. It selects the Indigo family and configures a playback-focused card with super-interleave, virtual mixer, and stereo big-endian 32-bit support.

## Important APIs/Data Structures
Important definitions are `INDIGO_FAMILY`, `ECHOCARD_INDIGO`, `ECHOCARD_NAME`, `ECHOCARD_HAS_VMIXER`, pipe indexes with 8 playback pipes and no inputs, bus indexes with 2 analog output busses, `card_fw`, `snd_echo_ids`, and `pcm_hardware_skel`. The PCM skeleton supports 32/44.1/48/88.2/96 kHz, up to 2 channels, and standard Echoaudio period limits.

## Control Flow
The wrapper composes the module by including `indigo_dsp.c`, `echoaudio_dsp.c`, and `echoaudio.c`. Runtime probe and PCM creation are handled by included common code using this file's PCI table, firmware index, and bus/pipe topology.

## Dependencies
It depends on `ea/loader_dsp.fw` and `ea/indigo_dsp.fw`, Linux PCI/module/firmware support, ALSA PCM/control headers, and `echoaudio.h`. The 56361 loader path is enabled through the Indigo family macros.

## Integration Points
The virtual mixer functions in `indigo_dsp.c` integrate with the generic vmixer restore path in `echoaudio_dsp.c`. `echoaudio.c` uses the no-input topology and PCM hardware constraints to expose the card to ALSA.

## Risks
The card has no input clock alternatives or ASIC, so shared paths must respect `asic_loaded = true` and internal-clock-only behavior. Incorrect bus counts would affect vmixer indexing and output routing.

## Test/Build Signals
Build coverage requires successful compilation of the included shared files under `INDIGO_FAMILY`. Runtime signals include firmware load, internal clock detection, vmixer updates, and playback at the advertised sample rates.
