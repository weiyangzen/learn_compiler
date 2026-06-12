# Research: sources/linux/sound/pci/echoaudio/gina20_dsp.c

## Purpose
This file provides Gina20-specific DSP behavior for the Echoaudio shared driver: hardware initialization, mixer defaults, clock detection, sample-rate changes, input gain, and S/PDIF professional mode.

## Important APIs/Data Structures
Important functions are `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()`, `set_sample_rate()`, `set_input_clock()`, `set_input_gain()`, `update_flags()`, and `set_professional_spdif()`. It uses `chip->dsp_code_to_load`, `spdif_status`, `clock_state`, `input_clock_types`, `comm_page->gd_clock_state`, `gd_spdif_status`, `gd_resampler_state`, `line_in_level`, and `flags`.

## Control Flow
`init_hw()` validates the subsystem ID, initializes the comm page, selects `FW_GINA20_DSP`, marks the no-ASIC card as loaded, enables internal/S/PDIF clocks, and calls `load_firmware()`. Sample-rate changes update Gina/Darla-specific audio state fields and send `DSP_VC_SET_GD_AUDIO_STATE`. S/PDIF input clock switches directly program the DSP state, while internal clock resets cached clock/S/PDIF state before reapplying the sample rate.

## Dependencies
This file depends on `init_dsp_comm_page()`, `load_firmware()`, `wait_handshake()`, `send_vector()`, `clear_handshake()`, `num_busses_in()`, and constants from `echoaudio_dsp.h`. It relies on the wrapper `gina20.c` for firmware indexes, family macros, and card identity constants.

## Integration Points
The wrapper includes this file before `echoaudio_dsp.c`, so these static functions satisfy hooks used by the generic firmware, mixer, and clock restore paths. ALSA mixer input gain and S/PDIF controls eventually call these functions through common Echoaudio code.

## Risks
The file only supports 44.1 and 48 kHz in its explicit clock-state mapping; other rates become no-change states while still updating `sample_rate`. Input gain adds `GL20_INPUT_GAIN_MAGIC_NUMBER`, so invalid gain ranges from higher layers could map poorly to hardware.

## Test/Build Signals
Compilation under `ECHOGALS_FAMILY` validates symbol availability. Runtime signals include successful DSP firmware load, internal/S/PDIF clock switching, input gain changes, and S/PDIF professional flag updates.
