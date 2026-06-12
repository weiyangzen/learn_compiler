# Research: sources/linux/sound/soc/intel/atom/sst-atom-controls.h

## Purpose
This header defines the firmware-facing command ABI, routing IDs, ASoC DAPM widget macros, ALSA control metadata structures, and SSP/gain/algo constants used by Atom SST DPCM controls.

## Important APIs/Data Structures
- Path and mixer identifiers include `SST_PATH_INDEX_*`, `SST_SWM_IN_*`, `SST_SWM_OUT_*`, and `SST_IP_*`.
- IPC and command enums define `SST_IPC_IA_CMD`, `SST_IPC_IA_SET_PARAMS`, `SST_TASK_SBA`, `SST_TASK_MMX`, `SBA_*`, `MMX_*`, and switch states.
- Packed firmware payloads include `sst_dsp_header`, `sst_cmd_set_swm`, `sst_cmd_set_media_path`, `sst_cmd_set_gain_dual`, `sst_cmd_sba_hw_set_ssp`, and `sst_param_sba_ssp_slot_map`.
- Widget/control helper structures include `sst_ids`, `sst_module`, `sst_gain_mixer_control`, `sst_gain_value`, `sst_algo_control`, and `sst_enum`.
- Macros such as `SST_PATH_INPUT`, `SST_SWM_MIXER`, `SST_GAIN_KCONTROLS`, and `SST_ALGO_KCONTROL_BYTES` compactly generate ASoC descriptors.
- Declared helpers are `sst_fill_ssp_slot()`, `sst_fill_ssp_config()`, and `sst_fill_ssp_defaults()`.

## Control Flow
This header has no executable control flow, but its macros shape runtime behavior in `sst-atom-controls.c`. DAPM widget macros embed `struct sst_ids` instances as widget private data. Control macros embed mixer/algo/slot state as kcontrol private data. Destination-fill macros produce the packed DSP destination fields used before byte-stream IPC submission.

## Dependencies
It includes `<sound/soc.h>` and `<sound/tlv.h>` and assumes Linux ASoC types such as `snd_soc_dapm_widget`, `snd_kcontrol_new`, and `soc_enum`. Its packed command layouts must match the Atom SST firmware ABI and the IPC wrapper in `sst-mfld-dsp.h`.

## Integration Points
`sst-atom-controls.c` consumes almost every definition here. `sst-mfld-platform-pcm.c` calls the declared SSP helpers via backend DAI operations. Platform stream maps use `MERR_DPCM_*` values from this header. Firmware command IDs connect this ASoC control layer to the lower SST IPC transport.

## Risks
The macros create compound-literal private data embedded in static descriptors; misuse outside the existing static-control pattern would be unsafe. ABI structures are packed and bitfield-heavy, so compiler, endian, or firmware contract changes are high risk. Several constants encode firmware path/module IDs directly, leaving little runtime validation if values drift.

## Test/Build Signals
Compiler errors in this header usually indicate ASoC API drift or command-structure mismatch in the control implementation. Runtime validation is indirect: DAPM graph creation, ALSA control registration, SSP setup, and firmware command acceptance verify that these constants and packed layouts remain compatible.
