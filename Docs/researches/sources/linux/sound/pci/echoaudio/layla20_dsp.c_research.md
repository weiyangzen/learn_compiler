# Research: sources/linux/sound/pci/echoaudio/layla20_dsp.c

## Purpose
This file implements Layla20-specific DSP behavior, including external-box ASIC checks, firmware/ASIC loading, clock detection, sample-rate programming, input/output clock control, input gain, and S/PDIF flags.

## Important APIs/Data Structures
Important functions are `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `check_asic_status()`, `load_asic()`, `set_sample_rate()`, `set_input_clock()`, `set_output_clock()`, `set_input_gain()`, `update_flags()`, and `set_professional_spdif()`. It uses `FW_LAYLA20_DSP`, `FW_LAYLA20_ASIC`, `input_clock_types`, `output_clock_types`, `comm_page->input_clock`, `output_clock`, `status_clocks`, and `line_in_level`.

## Control Flow
Initialization validates the Layla20 subsystem, initializes the comm page, marks MIDI present, selects DSP firmware, declares supported input/output clocks, and loads firmware. ASIC loading sends the Layla ASIC image and then runs `check_asic_status()`, which requires three successful responses across five attempts. Sample-rate setting updates `comm_page->sample_rate` only for internal clock and sends `DSP_VC_SET_LAYLA_SAMPLE_RATE`. Clock changes write encoded Layla20 clock values and send `DSP_VC_UPDATE_CLOCKS`.

## Dependencies
This file depends on `read_dsp()`, `load_asic_generic()`, `wait_handshake()`, `send_vector()`, `clear_handshake()`, and constants from `echoaudio_dsp.h`. The wrapper supplies firmware indexes, `LAYLA20`, MIDI support, and feature macros.

## Integration Points
The generic Echoaudio layer calls these hooks during probe, mixer default setup, clock control, and state restoration. `midi.c` is included by the wrapper and integrates with the common IRQ path because `init_hw()` sets `has_midi`.

## Risks
External-box ASIC status is explicitly unreliable, so false failures are possible. Output clock state is encoded into `comm_page->output_clock`, and the function overwrites its `clock` parameter with hardware encoding before saving, which can complicate reasoning about `chip->output_clock`.

## Test/Build Signals
Build the Layla20 module. Runtime signals include successful DSP/ASIC firmware load, three-of-five ASIC status success, internal/S/PDIF/word/super input clock behavior, output clock switching, MIDI creation, and input gain changes.
