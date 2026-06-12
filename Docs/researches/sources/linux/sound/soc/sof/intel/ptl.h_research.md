# Research: sources/linux/sound/soc/sof/intel/ptl.h

## Purpose
This header exposes Panther Lake-specific mic privacy capability bit definitions and the ops customization entry point used by the Intel SOF Panther Lake implementation.

## Important APIs/data structures
The public API is `sof_ptl_set_ops(struct snd_sof_dev *sdev, struct snd_sof_dsp_ops *dsp_ops)`. The macros `PTL_MICPVCP_DDZE_FORCED`, `PTL_MICPVCP_DDZE_ENABLED`, `PTL_MICPVCP_DDZLS_SDW`, and `PTL_MICPVCP_GET_SDW_MASK(x)` decode the first mic privacy capability word reported through IPC4 firmware data.

## Control flow
The header itself has no runtime control flow. It is included by Panther Lake code so the capability decoder and ops initializer can agree on bit positions. `PTL_MICPVCP_GET_SDW_MASK()` masks and shifts the SoundWire device disable zone lane selection field before it is passed to HDA/MLink mic privacy helpers.

## Dependencies
The macros require kernel bit helpers such as `BIT()` and `GENMASK()` to be visible through including source context. The function declaration relies on forward declarations or included definitions for `struct snd_sof_dev` and `struct snd_sof_dsp_ops`.

## Integration points
`ptl.c` uses every macro and implements `sof_ptl_set_ops()`. PCI platform descriptors for Panther Lake can reference this initializer indirectly through Intel platform setup. The bit definitions bridge firmware IPC4 mic privacy capability data and host-side HDA/SoundWire privacy programming.

## Risks
Bit positions are hardware/firmware ABI details; changing them would break mic privacy mask programming. The helper extracts only the SoundWire mask field, so future capability words or non-SoundWire privacy paths would need explicit additions. The header assumes common SOF include ordering supplies bit macros.

## Test/build signals
Build success verifies the macro dependencies and the exported initializer signature. Runtime validation comes indirectly through Panther Lake IPC4 boot and microphone privacy events being configured only when enabled and not forced by firmware.
