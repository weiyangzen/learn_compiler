# Research: sources/linux/sound/pci/echoaudio/indigodjx_dsp.c

## Purpose
This small file provides Indigo DJx-specific initialization and mixer defaults. It delegates sample-rate, vmixer, clock detection, and no-ASIC behavior to `indigo_express_dsp.c`.

## Important APIs/Data Structures
Important functions are `init_hw()` and `set_mixer_defaults()`. It uses `FW_INDIGO_DJX_DSP`, `INDIGO_DJX`, `chip->device_id`, `subdevice_id`, `bad_board`, `dsp_code_to_load`, `asic_loaded`, and `input_clock_types`.

## Control Flow
`init_hw()` validates the subsystem ID, initializes the DSP comm page, stores device identifiers, marks the board bad during setup, selects the DJx firmware, marks ASIC loaded because there is none, sets internal-only clock support, loads firmware, and clears `bad_board` on success. Mixer defaults simply call `init_line_levels()`.

## Dependencies
It depends on `init_dsp_comm_page()`, `load_firmware()`, `init_line_levels()`, and helper prototypes implemented by `indigo_express_dsp.c`. Firmware indexes and card constants are defined in `indigodjx.c`.

## Integration Points
`indigodjx.c` includes this file before the Express shared file and generic Echoaudio implementation. The functions here satisfy the generic hardware-init hooks for the DJx variant.

## Risks
Because helper implementations are supplied by a later included C file, inclusion order is mandatory. This file assumes no external clocks and no ASIC; changing hardware support would require both this file and the Express shared code.

## Test/Build Signals
Build the Indigo DJx module and validate firmware loading, internal clock setup, and mixer default restoration. Runtime sample-rate and vmixer tests are covered through `indigo_express_dsp.c`.
