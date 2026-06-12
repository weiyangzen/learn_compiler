# Research: sources/linux/sound/pci/echoaudio/indigoio_dsp.c

## Purpose
This file implements Indigo IO-specific DSP behavior: initialization, no-ASIC behavior, internal clock reporting, sample-rate programming, and vmixer routing for a stereo I/O card.

## Important APIs/Data Structures
Important functions are `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()`, `set_sample_rate()`, `set_vmixer_gain()`, and `update_vmixer_level()`. It uses `FW_INDIGO_IO_DSP`, `INDIGO_IO`, `comm_page->sample_rate`, `comm_page->vmixer`, and `DSP_VC_UPDATE_CLOCKS`.

## Control Flow
Initialization validates the card, initializes the comm page, selects firmware, marks the no-ASIC card loaded, sets internal-only clocks, and loads firmware. Unlike base Indigo, `set_sample_rate()` writes the requested rate directly to `comm_page->sample_rate` and sends `DSP_VC_UPDATE_CLOCKS` without an explicit rate switch table in this file. Vmixer updates follow the common output-by-pipe index formula.

## Dependencies
This file depends on generic Echoaudio DSP helpers, wrapper-defined constants, and bus/pipe count helpers. It is included by `indigoio.c` before common DSP and ALSA code.

## Integration Points
Monitor support is enabled by the wrapper and handled in common code; vmixer hooks are provided here. PCM setup uses the wrapper's stereo I/O topology and this file's sample-rate callback.

## Risks
The lack of explicit rate validation means validation must come from ALSA PCM constraints or higher layers. Vmixer and monitor controls both depend on correct stereo bus/input topology.

## Test/Build Signals
Build the Indigo IO module. Runtime signals include firmware loading, stereo capture/playback, accepted sample-rate changes, monitor controls, and vmixer route updates.
