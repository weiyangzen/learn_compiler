# Research: sources/linux/sound/pci/echoaudio/darla24_dsp.c

## Purpose
This file implements Darla24-specific DSP initialization, clock detection, and sample-rate/input-clock programming.

## Important APIs and Data Structures
Important static functions are `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()`, `set_sample_rate()`, and `set_input_clock()`. It uses `struct echoaudio` fields including firmware index, input clock types, input clock selection, sample rate, and comm-page clock state.

## Control Flow
`init_hw()` validates the subsystem ID, initializes the comm page, sets the firmware index, marks ASIC as loaded because none is present, enables internal and ESync clock types, loads firmware, and clears the bad-board flag. `detect_input_clocks()` maps DSP status clock bits to internal plus optional ESync. `set_sample_rate()` maps supported rates from 8 kHz to 96 kHz to GD24 clock codes, waits for DSP handshake, overrides to external sync when ESync is selected, updates the comm page, and sends the audio-state vector. `set_input_clock()` accepts internal or ESync and then re-applies the current sample rate.

## Dependencies
It depends on wrapper-defined `FW_DARLA24_DSP`, Echoaudio DSP constants, and generic helper functions from the included shared implementation.

## Integration Points
It is included by `darla24.c` to provide card-specific hooks used by `echoaudio.c` control and PCM paths.

## Risks
Unsupported sample rates return `-EINVAL`. ESync mode changes how `set_sample_rate()` programs the clock, so control ordering matters. The no-ASIC assumption must remain true for all matched Darla24 subsystem revisions.

## Test and Build Signals
Build signal is successful Darla24 module compilation. Runtime signals include firmware load, clock-source control showing ESync when configured, and successful rate programming across the declared range.
