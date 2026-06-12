# Research: sources/linux/sound/pci/echoaudio/echo3g.c

## Purpose
This file is the Echo3G card wrapper. It declares Echo3G capabilities, dynamic pipe/bus indexing, firmware files, PCI IDs, PCM hardware limits, and includes the shared 3G/generic driver code.

## Important APIs and Data Structures
Feature macros enable monitor, ASIC, nominal levels, super-interleave, digital I/O, digital mode switch, ADAT, external clock, big-endian stereo, MIDI, and phantom power. Pipe and bus macros defer several indexes to `struct echoaudio` fields because they depend on the connected 3G external box. `card_fw` lists loader, DSP, and ASIC firmware. `pcm_hardware_skel` supports common fixed rates plus continuous rates from 32 kHz to 100 kHz.

## Control Flow
This wrapper provides compile-time configuration and includes `echo3g_dsp.c`, `echoaudio_dsp.c`, `echoaudio_3g.c`, `echoaudio.c`, and `midi.c` to form the full Echo3G module.

## Dependencies
It depends on Linux/ALSA PCI, firmware, rawmidi, PCM/control APIs, `echoaudio.h`, and the included implementation files.

## Integration Points
The included 3G DSP code detects whether a Gina3G or Layla3G box is attached and fills dynamic pipe/bus indexes used by `echoaudio.h` inline helpers and generic PCM/control code.

## Risks
Dynamic channel layout depends on firmware/ASIC load result; failures abort probe. The include-based build means macro order is critical. Continuous sample-rate support relies on correct 3G frequency register programming.

## Test and Build Signals
Build signal is successful `snd-echo3g` module compilation. Runtime signals include firmware requests for loader, DSP, and ASIC files, external box detection, correct Gina3G/Layla3G channel counts, MIDI device creation when available, and digital mode controls.
