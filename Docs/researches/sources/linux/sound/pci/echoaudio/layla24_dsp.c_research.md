# Research: sources/linux/sound/pci/echoaudio/layla24_dsp.c

## Purpose
This file implements Layla24-specific DSP behavior: initialization, dual ASIC loading, clock detection, standard and continuous sample-rate programming, input clock selection, external ASIC switching for digital modes, and GML digital-mode hooks.

## Important APIs/Data Structures
Important functions are `init_hw()`, `set_mixer_defaults()`, `detect_input_clocks()`, `load_asic()`, `set_sample_rate()`, `set_input_clock()`, `switch_asic()`, and `dsp_set_digital_mode()`. It uses `FW_LAYLA24_DSP`, `FW_LAYLA24_1_ASIC`, `FW_LAYLA24_2A_ASIC`, `FW_LAYLA24_2S_ASIC`, `comm_page->control_register`, `sample_rate`, `status_clocks`, `monitors`, and `asic_code`.

## Control Flow
Initialization validates the card, enables MIDI, selects DSP firmware, declares clock and digital modes, loads firmware/ASICs, clears `bad_board`, and initializes line levels. `load_asic()` loads the PCI-card ASIC and then the external S/PDIF ASIC before checking status. `set_sample_rate()` maps known rates to GML clock bits or uses Layla24 continuous frequency mode for non-standard rates by programming `DSP_VC_SET_LAYLA24_FREQUENCY_REG`. Digital mode changes may switch the external ASIC between S/PDIF and ADAT images, then rewrite GML mode bits.

## Dependencies
This file depends on generic firmware/ASIC helpers, shared GML functions, firmware indexes from `layla24.c`, and Echo clock/digital constants. It uses `kmemdup()`/`kfree()` to preserve monitor state across external ASIC reloads.

## Integration Points
`echoaudio_gml.c` delegates digital-mode changes to `dsp_set_digital_mode()` here. The common state restore path calls `set_sample_rate()`, `set_input_clock()`, and digital/S/PDIF helpers. MIDI support is integrated through `midi.c`.

## Risks
Continuous rate mode has special bounds and frequency-register math. ADAT is incompatible with rates >= 50 kHz. ASIC switching can sleep and temporarily mutes/restores monitor state, so lock and state ordering are sensitive.

## Test/Build Signals
Build the Layla24 module. Runtime signals include dual ASIC load success, standard and continuous sample-rate changes, ADAT/S/PDIF ASIC switching, word/S/PDIF/ADAT clock selection, MIDI operation, and monitor state preservation.
