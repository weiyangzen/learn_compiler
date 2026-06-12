# Research: sources/linux/drivers/usb/gadget/function/u_midi2.h

## Purpose
This header defines configfs option structures for the USB MIDI 2.0 gadget function and its Universal MIDI Packet endpoints and function blocks.

## Important APIs and Data Structures
`struct f_midi2_block_info` describes a UMP function block: direction, group ranges, MIDI 1.0 group mapping, UI hint, MIDI-CI version, SysEx8 stream count, MIDI 1.0 role, active flag, and name. `struct f_midi2_ep_info` describes endpoint protocol capabilities/default, manufacturer/family/model IDs, software revision, endpoint name, and product ID. `struct f_midi2_card_info` stores card-level processing mode, static-block mode, request size/count, and interface name. Option wrappers `f_midi2_block_opts`, `f_midi2_ep_opts`, and `f_midi2_opts` form configfs groups for blocks, endpoints, and the whole function.

## Control Flow
The function instance owns `f_midi2_opts`, which tracks up to `MAX_UMP_EPS` endpoint option groups. Each endpoint option can point to multiple block option groups, and bind-time descriptor/card construction consumes the nested info structures.

## Dependencies
The header depends on USB composite declarations, ALSA UMP constants from `<sound/asound.h>`, and configfs group support.

## Integration Points
`f_midi2.c` uses this hierarchy to expose MIDI 2.0 endpoint and function-block configuration through configfs, then maps it into USB MIDI 2.0 descriptors and ALSA UMP device state.

## Risks
The numeric fields have protocol-defined ranges documented in comments but not enforced by this header. Pointer links between blocks, endpoints, and root options must be maintained during configfs create/remove. `MAX_UMP_EPS` and `SNDRV_UMP_MAX_BLOCKS` bound array usage.

## Test and Build Signals
Build signal is successful MIDI 2.0 function compilation with ALSA UMP headers. Runtime validation includes creating endpoint/block configfs groups, rejecting out-of-range settings in implementation code, host MIDI 2.0 enumeration, ALSA UMP device creation, and clean removal of nested groups.
