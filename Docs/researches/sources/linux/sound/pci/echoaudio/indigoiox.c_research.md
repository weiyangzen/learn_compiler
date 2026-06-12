# Research: sources/linux/sound/pci/echoaudio/indigoiox.c

## Purpose
This wrapper builds the Echoaudio Indigo IOx Express variant. It defines a stereo I/O card with monitor and vmixer support and composes IOx initialization with Express-specific sample-rate code.

## Important APIs/Data Structures
Important definitions include `ECHOCARD_INDIGO_IOX`, pipe indexes with 8 playback pipes and 2 input pipes, bus indexes with stereo output/input, firmware declarations for `loader_dsp.fw` and `indigo_iox_dsp.fw`, the IOx PCI ID, and `pcm_hardware_skel`. PCM supports 32/44.1/48/64/88.2/96 kHz and up to 2 channels.

## Control Flow
The wrapper includes `indigoiox_dsp.c`, `indigo_express_dsp.c`, `echoaudio_dsp.c`, and `echoaudio.c`. IOx-specific code performs hardware init and mixer defaults; Express code supplies rate programming, vmixer, no-ASIC loading, and internal clock reporting.

## Dependencies
It depends on firmware `ea/loader_dsp.fw` and `ea/indigo_iox_dsp.fw`, Express clock constants from `echoaudio_dsp.h`, and the common Echoaudio ALSA stack.

## Integration Points
This wrapper bridges the common Echoaudio PCI/PCM implementation with Express shared DSP code. Its monitor and vmixer feature macros determine which controls the included common code exposes.

## Risks
The accepted sample rates are limited by `indigo_express_dsp.c`, so the PCM table and DSP switch must remain synchronized. C-inclusion order is critical because `indigoiox_dsp.c` declares helpers implemented later by the Express file.

## Test/Build Signals
Compilation of the IOx module is the build signal. Runtime validation includes PCI ID matching, firmware load, 64 kHz support, stereo capture/playback, monitor controls, and vmixer routing.
