# Research: sources/linux/sound/firewire/bebob/bebob_command.c

## Purpose
This file implements AV/C audio selector and BridgeCo extension commands used to query and control BeBoB device topology.

## Important APIs/Data Structures
`avc_audio_set_selector()` and `avc_audio_get_selector()` operate on AV/C audio function block selectors. BridgeCo helpers retrieve plug type, channel count, channel positions, section type, plug input, and stream-format entries. Command buffers are byte arrays with fixed AV/C opcodes and masks passed to `fcp_avc_transaction()`.

## Control Flow
Each function builds an AV/C command buffer, performs an FCP AV/C transaction, checks returned length and response status, extracts a result, and frees temporary memory. Stream-format and channel-position calls shift returned payload data down with `memmove()` for easier parsing by callers.

## Dependencies
The implementation depends on `bebob.h`, FCP AV/C transactions, kernel allocation, and BridgeCo address layouts defined in the header.

## Integration Points
`bebob_stream.c` uses these commands for stream formation discovery, channel mapping, clock-source detection, and MIDI port detection. Vendor files use selector commands for custom clock and digital-interface controls.

## Risks
The commands rely on precise response-length checks and status-code interpretation. Devices returning `IN TRANSITION` require caller retries in selected paths only. Incorrect masks or buffer lengths would cause FCP failures or misparsed topology.

## Test/Build Signals
Build validates exported prototypes. Runtime signals include successful stream discovery, correct clock-source reporting, and no `fail to get` messages from BeBoB stream discovery paths.
