# Research: sources/linux/sound/pci/echoaudio/mia_dsp.c

## Purpose
This file implements Mia-specific DSP behavior: hardware initialization, optional MIDI detection, no-ASIC loading, S/PDIF clock detection, sample-rate and clock programming, vmixer routing, and S/PDIF professional mode.

## Important APIs/Data Structures
Important functions are `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()`, `set_sample_rate()`, `set_input_clock()`, `set_vmixer_gain()`, `update_vmixer_level()`, `update_flags()`, and `set_professional_spdif()`. It uses `FW_MIA_DSP`, `MIA_MIDI_REV`, `MIA_*` control constants, `comm_page->control_register`, `flags`, `status_clocks`, `vmixer`, and `input_clock`.

## Control Flow
Initialization validates the Mia subsystem, initializes the comm page, selects DSP firmware, marks the no-ASIC card loaded, conditionally sets `has_midi` when the revision nibble matches `MIA_MIDI_REV`, declares internal/S/PDIF clocks, and loads firmware. `set_sample_rate()` maps supported rates to Mia control-register values, ORs in S/PDIF clock mode when selected, writes the comm page, and sends `DSP_VC_UPDATE_CLOCKS`. S/PDIF professional mode toggles `DSP_FLAG_PROFESSIONAL_SPDIF` and sends `DSP_VC_UPDATE_FLAGS`.

## Dependencies
This file depends on generic Echoaudio DSP helpers, wrapper firmware indexes, MIDI constants, and bus/pipe count helpers. It is included before `echoaudio_dsp.c`, so its static hooks are visible in the final translation unit.

## Integration Points
The common Echoaudio code calls these hooks for initialization, clocks, mixer restore, vmixer, and S/PDIF controls. The wrapper includes `midi.c`, with actual MIDI creation gated by `chip->has_midi`.

## Risks
MIDI presence is revision-dependent, so assumptions based only on `ECHOCARD_HAS_MIDI` are unsafe. Unsupported sample rates return `-EINVAL`; higher-level PCM constraints must match the switch. S/PDIF clock mode is encoded as a bit overlay on the selected rate.

## Test/Build Signals
Build the Mia module. Runtime signals include firmware loading, optional rawmidi presence by revision, S/PDIF clock switching, vmixer updates, and accepted rate programming for 32/44.1/48/88.2/96 kHz.
