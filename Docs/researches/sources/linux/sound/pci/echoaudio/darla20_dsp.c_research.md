# Research: sources/linux/sound/pci/echoaudio/darla20_dsp.c

## Purpose
This file provides Darla20-specific DSP and clock operations consumed by the generic Echoaudio driver.

## Important APIs and Data Structures
Important static functions are `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()`, and `set_sample_rate()`. It sets fields in `struct echoaudio`, especially device IDs, firmware index, S/PDIF status, clock state, ASIC loaded flag, and input clock capabilities.

## Control Flow
`init_hw()` validates the subsystem ID, initializes the DSP communication page, marks the board bad until firmware loads, sets Darla20 defaults, loads firmware, and clears `bad_board` on success. `set_mixer_defaults()` delegates to `init_line_levels()`. Clock detection always returns internal clock only. `load_asic()` is a no-op because Darla20 has no ASIC. `set_sample_rate()` waits for DSP handshake, maps 44.1/48 kHz to GD clock and S/PDIF status values, updates the comm page, clears handshake, and sends `DSP_VC_SET_GD_AUDIO_STATE`.

## Dependencies
The file depends on definitions from `echoaudio.h`, wrapper-provided `FW_DARLA20_DSP`, DSP command constants, and generic functions such as `init_dsp_comm_page()`, `load_firmware()`, `wait_handshake()`, `clear_handshake()`, and `send_vector()`.

## Integration Points
It is included by `darla20.c` before generic DSP and driver code, supplying card-specific hooks used by `echoaudio.c` and `echoaudio_dsp.c`.

## Risks
Only 44.1 and 48 kHz receive explicit clock/S/PDIF state mapping; other rates are passed as no-change states despite the wrapper hardware limits. DSP handshake failures return `-EIO` and leave sample-rate state unchanged.

## Test and Build Signals
Build signal is successful Darla20 module compilation. Runtime signals include successful firmware load, internal-only clock reporting, and correct 44.1/48 kHz sample-rate programming.
