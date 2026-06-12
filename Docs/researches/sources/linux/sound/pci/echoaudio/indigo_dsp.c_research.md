# Research: sources/linux/sound/pci/echoaudio/indigo_dsp.c

## Purpose
This file implements base Indigo DSP behavior: initialization, no-ASIC loading, internal-only clock reporting, sample-rate programming, and vmixer programming.

## Important APIs/Data Structures
Important functions are `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()`, `set_sample_rate()`, `set_vmixer_gain()`, and `update_vmixer_level()`. It uses `chip->dsp_code_to_load`, `asic_loaded`, `input_clock_types`, `comm_page->control_register`, `comm_page->sample_rate`, and `comm_page->vmixer`.

## Control Flow
`init_hw()` validates the Indigo subsystem ID, initializes the comm page, selects `FW_INDIGO_DSP`, marks the no-ASIC card loaded, sets internal-only clock support, and loads firmware. `set_sample_rate()` maps 32/44.1/48/88.2/96 kHz to Mia-style control-register values, writes them after a handshake, and sends `DSP_VC_UPDATE_CLOCKS`. Vmixer changes update the saved matrix and comm-page vmixer index, then `update_vmixer_level()` sends `DSP_VC_SET_VMIXER_GAIN`.

## Dependencies
This file depends on common DSP helpers, `MIA_*` control-register constants, bus/pipe count helpers, and firmware indexes from `indigo.c`.

## Integration Points
The generic Echoaudio restore path calls the vmixer helpers when `ECHOCARD_HAS_VMIXER` is set. The wrapper combines this file with `echoaudio_dsp.c` and `echoaudio.c` to expose an ALSA playback device with virtual mixer controls.

## Risks
The code reuses Mia control constants for Indigo hardware, so future rate changes must preserve that implicit compatibility. Vmixer indexing depends on output bus and playback pipe counts supplied by the wrapper.

## Test/Build Signals
Build the base Indigo module. Runtime signals include firmware load, internal clock detection, successful accepted sample-rate changes, and vmixer updates reflected in playback routing.
