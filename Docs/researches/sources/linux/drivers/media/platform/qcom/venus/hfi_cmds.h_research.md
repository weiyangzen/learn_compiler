# Research: sources/linux/drivers/media/platform/qcom/venus/hfi_cmds.h

## Purpose
This header defines HFI command IDs, command packet layouts, and packet-builder prototypes for the Venus firmware command interface.

## Important APIs/Data Structures
It declares system command packet structs, session command packet structs, buffer command packets, ETB/FTB packet formats, sequence-header packets, flush packets, release-buffer packets, SFR/test-SSR structs, and all builder prototypes implemented in `hfi_cmds.c`.

## Control Flow
There is no executable control flow. Packet layout declarations are consumed by builders and low-level queue submission code.

## Dependencies
The header includes `hfi.h`, which brings in HFI helper structs/constants. Flexible and counted arrays encode variable-length resource, property, and buffer payloads.

## Integration Points
`hfi_cmds.c` fills these packet structs. Low-level HFI queue code sends the resulting headers/payloads to firmware. `hfi_msgs.c` handles the corresponding completion and event packet types.

## Risks
Struct layout is firmware ABI. Field order, size, and counted-array usage must match firmware exactly. Some release-buffer size calculations mirror set-buffer packet structs, so layout changes need paired review. Variable-length payloads require enough caller-allocated storage.

## Test/Build Signals
Build signals catch missing protocol types but not ABI drift. Runtime signals include firmware accepting system/session commands, successful buffer registration/release, correct sequence-header handling, and absence of bad-packet or invalid-command responses.
