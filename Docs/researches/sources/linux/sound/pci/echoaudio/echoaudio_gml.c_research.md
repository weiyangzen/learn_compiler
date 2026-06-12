# Research: sources/linux/sound/pci/echoaudio/echoaudio_gml.c

## Purpose
This file contains shared digital-control helpers for the Gina24, Layla24, and Mona class of Echoaudio cards. It centralizes ASIC status checking, control-register writes, digital input auto-mute, digital mode switching, and S/PDIF professional/consumer formatting.

## Important APIs/Data Structures
Important functions are `check_asic_status()`, `write_control_reg()`, `set_input_auto_mute()`, `set_digital_mode()`, and `set_professional_spdif()`. They operate on `struct echoaudio`, especially `chip->comm_page->control_register`, `digital_in_automute`, `digital_mode`, `digital_modes`, `professional_spdif`, `pipe_alloc_mask`, and per-channel gain arrays.

## Control Flow
`check_asic_status()` sends `DSP_VC_TEST_ASIC` and reads a DSP response to set `chip->asic_loaded`. `write_control_reg()` folds in the auto-mute bit, waits for the DSP handshake, writes the little-endian control register, clears the handshake, and sends `DSP_VC_WRITE_CONTROL_REG`. `set_digital_mode()` rejects changes while pipes are open, calls the board-specific `dsp_set_digital_mode()`, and if ADAT boundaries changed, restores monitor/input/output levels. `set_professional_spdif()` rewrites S/PDIF format and sample-rate bits before forcing the control register update.

## Dependencies
This file depends on GML constants from `echoaudio_dsp.h`, shared DSP helpers from `echoaudio_dsp.c`, and board-specific functions `set_input_clock()`, `dsp_set_digital_mode()`, `set_input_gain()`, and monitor/output update helpers. It assumes the including board has digital I/O and a GML-style control register.

## Integration Points
Gina24, Layla24, and Mona board wrappers include this file after their board-specific DSP file and before `echoaudio.c`. ALSA controls for digital mode, S/PDIF mode, clocking, and auto-mute reach this code through the common Echoaudio control layer.

## Risks
Digital mode changes are constrained by open PCM pipes and current clock source; violating those constraints returns errors or forces internal 48 kHz. Control-register bit masks must stay aligned with firmware. The ADAT transition path updates mixer state under lock and can expose issues if helper functions sleep unexpectedly.

## Test/Build Signals
Compilation of Gina24, Layla24, and Mona is the direct build signal. Runtime signals include successful ASIC tests, digital-mode switching, auto-mute behavior, S/PDIF professional/consumer status, and preserved mixer levels after ADAT changes.
