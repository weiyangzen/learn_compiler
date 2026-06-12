# Research: sources/linux/sound/pci/echoaudio/indigoiox_dsp.c

## Purpose
This file provides Indigo IOx-specific hardware initialization and mixer defaults. The Express shared file supplies sample-rate, vmixer, clock detection, and no-ASIC operations.

## Important APIs/Data Structures
Important functions are `init_hw()` and `set_mixer_defaults()`. It uses `FW_INDIGO_IOX_DSP`, `INDIGO_IOX`, `device_id`, `subdevice_id`, `dsp_code_to_load`, `bad_board`, `asic_loaded`, and `input_clock_types`.

## Control Flow
`init_hw()` validates the IOx subsystem, initializes `comm_page`, selects IOx DSP firmware, marks ASIC loaded, limits clocks to internal, calls `load_firmware()`, and clears `bad_board` on success. `set_mixer_defaults()` calls `init_line_levels()`.

## Dependencies
It depends on common DSP initialization functions and on later-included `indigo_express_dsp.c` for helper implementations. Firmware and card constants are supplied by `indigoiox.c`.

## Integration Points
The wrapper includes this file before `indigo_express_dsp.c`, then generic DSP and ALSA code. The functions here are the IOx-specific hooks consumed by the common probe path.

## Risks
Inclusion order is a key risk because helper prototypes are resolved by another included C file. Hardware assumptions are internal clock only and no ASIC.

## Test/Build Signals
Build the Indigo IOx module. Runtime validation is firmware load, internal clock reporting, mixer default restoration, plus Express shared tests for sample-rate and vmixer behavior.
