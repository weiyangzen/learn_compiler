# Research: sources/linux/sound/pci/echoaudio/gina20.c

## Purpose
This is the ALSA PCI module wrapper for the Echoaudio Gina20 card. It selects the Echogals family, declares Gina20 capabilities, firmware, PCI IDs, PCM hardware limits, and includes the shared Echoaudio implementation files that become the actual module body.

## Important APIs/Data Structures
Important definitions are `ECHOGALS_FAMILY`, `ECHOCARD_GINA20`, `ECHOCARD_NAME`, feature macros for monitor/input gain/digital I/O/external clock, pipe and bus index constants, `card_fw`, `snd_echo_ids`, and `pcm_hardware_skel`. The PCM skeleton advertises mmap/interleaved/block-transfer/pause/sync-start support, 8/16/24/32-bit formats, 44.1/48 kHz rates, stereo channel limits, and period bounds.

## Control Flow
There is no explicit function control flow in this wrapper. Compilation proceeds by defining card macros and then including `gina20_dsp.c`, `echoaudio_dsp.c`, and `echoaudio.c`. Probe and runtime control are supplied by the included common driver and use the wrapper's firmware table and PCI ID table.

## Dependencies
The wrapper depends on Linux PCI/module/firmware/I/O headers, ALSA core/control/PCM/init headers, and `echoaudio.h`. It requires `ea/gina20_dsp.fw` and supports the Motorola/Freescale DSP 56301 PCI ID with Echo subsystem `0x0020`.

## Integration Points
The module integrates Gina20-specific DSP behavior from `gina20_dsp.c` with the generic DSP and ALSA card logic. The pipe/bus constants drive common mixer, PCM, and monitoring code compiled in from the shared implementation.

## Risks
Because this file uses direct C inclusion, macro order and feature definitions are build-critical. Incorrect pipe or bus indexes would misroute PCM and mixer controls. Firmware absence prevents the board from loading.

## Test/Build Signals
The key build signal is successful compilation of the Gina20 module with the included shared sources. Runtime signals include matching the listed PCI ID, requesting `gina20_dsp.fw`, creating PCM devices with the declared constraints, and successful 44.1/48 kHz playback/capture.
