# Research: sources/linux/sound/pci/echoaudio/darla20.c

## Purpose
This file is the Darla20 card wrapper. It defines Darla20 feature macros, channel layout, firmware, PCI IDs, PCM hardware limits, and includes the shared Echoaudio implementation.

## Important APIs and Data Structures
Macros identify the card as `ECHOCARD_DARLA20`, name it `Darla20`, and enable monitor support. Pipe and bus index macros describe 8 analog outputs and 2 analog inputs. `card_fw` names `darla20_dsp.fw`; `snd_echo_ids` matches the Darla20 PCI subsystem; `pcm_hardware_skel` defines supported formats, 44.1/48 kHz rates, channel limits, buffers, and periods.

## Control Flow
The wrapper itself has no driver callbacks. It sets compile-time constants and then includes `darla20_dsp.c`, `echoaudio_dsp.c`, and `echoaudio.c`, which generate the complete module for this card.

## Dependencies
It depends on Linux PCI/module/firmware APIs, ALSA core/control/PCM APIs, `echoaudio.h`, and the included implementation files.

## Integration Points
The included generic `echoaudio.c` uses the wrapper's macros and static tables for module metadata, PCI matching, PCM construction, firmware loading, and card-specific hardware initialization.

## Risks
The direct include model means macro definitions must appear before shared code. Any mismatch in pipe/bus indexes affects all PCM and control routing. Firmware name and PCI subsystem IDs must remain aligned with hardware.

## Test and Build Signals
Build signal is successful `snd-darla20` module compilation. Runtime signals include firmware request for `ea/darla20_dsp.fw`, successful probe, 8-output/2-input PCM exposure, and working monitor mixer controls.
