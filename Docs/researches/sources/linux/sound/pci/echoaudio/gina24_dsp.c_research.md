# Research: sources/linux/sound/pci/echoaudio/gina24_dsp.c

## Purpose
This file implements Gina24-specific DSP setup, ASIC loading, sample-rate programming, input clock handling, clock detection, and digital mode changes.

## Important APIs/Data Structures
Important functions include `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()`, `set_sample_rate()`, `set_input_clock()`, and `dsp_set_digital_mode()`. It uses `chip->device_id`, `subdevice_id`, `dsp_code_to_load`, `digital_modes`, `input_clock_types`, `asic_code`, `comm_page->control_register`, `status_clocks`, and GML clock/digital bits.

## Control Flow
Initialization validates Gina24 subsystem IDs, initializes the comm page, selects 56301 or 56361 DSP firmware and available digital modes, then calls `load_firmware()`. `load_asic()` selects the matching ASIC image, loads it with `load_asic_generic()`, checks status, and writes a 48 kHz internal S/PDIF RCA control register. `set_sample_rate()` programs GML clock bits only for internal clock; external clock mode records the requested rate without changing the clock register. Digital mode switching forces incompatible clocks back to internal 48 kHz and then rewrites the GML digital mode bits.

## Dependencies
This file depends on shared GML helpers declared in `echoaudio_gml.c`, generic DSP helpers in `echoaudio_dsp.c`, and firmware indexes from `gina24.c`. It requires GML constants, `DEVICE_ID_56361`, and Echo clock/digital mode constants.

## Integration Points
`echoaudio_gml.c` calls `dsp_set_digital_mode()` from this file, while the common Echoaudio layer calls `init_hw()`, `set_sample_rate()`, `set_input_clock()`, and `detect_input_clocks()` through the included static implementation model. It integrates with ALSA controls for ADAT/S/PDIF mode and external clock selection.

## Risks
The card has two DSP generations with different firmware and digital-mode capabilities. ADAT rejects rates >= 50 kHz, and S/PDIF/ADAT clocks are mode-dependent. A mismatch between selected firmware indexes and `device_id` would prevent usable hardware init.

## Test/Build Signals
Build both 56301 and 56361 macro paths by compiling the Gina24 module. Runtime signals include ASIC status success, clock detect bit mapping, sample-rate programming from 8 kHz to 96 kHz, and successful ADAT/S/PDIF/CD-ROM mode transitions where supported.
