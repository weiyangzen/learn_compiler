# Research: sources/linux/include/sound/sof/xtensa.h

## Purpose
Defines the Xtensa-specific SOF DSP oops register dump layout.

## Important APIs/Data Structures
- Structures: `sof_ipc_dsp_oops_xtensa`, `sof_ipc_dsp_oops_arch_hdr`, `sof_ipc_dsp_oops_plat_hdr`.
- Key macros/constants include `__INCLUDE_SOUND_SOF_XTENSA_H__`.

## Control Flow
When firmware reports a panic on Xtensa, crash handling interprets the saved register fields in `sof_ipc_dsp_oops_xtensa` after the common panic data.

## Dependencies
Direct includes: `<sound/sof/header.h>`.

## Integration Points
Used by SOF debug/panic reporting paths for Xtensa DSP platforms.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
