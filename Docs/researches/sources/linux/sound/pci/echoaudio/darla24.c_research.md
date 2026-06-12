# Research: sources/linux/sound/pci/echoaudio/darla24.c

## Purpose
This file is the Darla24 card wrapper. It defines card identity, capabilities, pipe/bus layout, firmware, PCI IDs, and PCM hardware capabilities before including shared Echoaudio driver code.

## Important APIs and Data Structures
Macros identify the card as `ECHOCARD_DARLA24`, name it `Darla24`, and enable monitor, input/output nominal level, external clock, and super-interleave features. Pipe and bus indexes describe 8 analog outputs and 2 analog inputs. `card_fw` names `darla24_dsp.fw`; `snd_echo_ids` matches two Darla24 subsystem revisions; `pcm_hardware_skel` supports 8 kHz through 96 kHz rates and up to 8 channels.

## Control Flow
The file establishes compile-time configuration and then includes `darla24_dsp.c`, `echoaudio_dsp.c`, and `echoaudio.c` to produce the complete driver.

## Dependencies
It depends on Linux/ALSA headers, `echoaudio.h`, and the included card-specific and generic implementation files.

## Integration Points
The generic driver uses these macros to expose ALSA PCM/control capabilities, firmware metadata, and card-specific DSP hooks.

## Risks
Feature macros alter generic code compilation; an incorrect macro combination can create controls that the hardware-specific DSP functions do not support. Pipe/bus constants drive PCM routing and mixer control counts.

## Test and Build Signals
Build signal is successful `snd-darla24` module compilation. Runtime signals include firmware request for `ea/darla24_dsp.fw`, PCM exposure with 8-channel playback capability, ESync clock control, and nominal-level controls.
