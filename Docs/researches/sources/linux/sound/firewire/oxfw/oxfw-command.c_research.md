# Research: sources/linux/sound/firewire/oxfw/oxfw-command.c

## Purpose
This file implements AV/C FCP command helpers for OXFW devices, specifically stream format set/get and signal-format inquiry.

## Important APIs/Data Structures
Exports are `avc_stream_set_format()`, `avc_stream_get_format()`, and `avc_general_inquiry_sig_fmt()`. They build byte buffers for AV/C Extended Stream Format Information and signal-format inquiry commands, then call `fcp_avc_transaction()`.

## Control Flow
Set-format allocates a command buffer, fills AV/C control headers plus the requested format, validates the response length and status, then frees the buffer. Get-format builds a STATUS command for either SINGLE or LIST subfunction, validates response fields and entry ID, then strips protocol headers so callers receive only stream-format data. Signal-format inquiry maps a sample rate to CIP SFC and sends a SPECIFIC INQUIRY command.

## Dependencies
The file depends on `oxfw.h`, AV/C direction enums, `fcp_avc_transaction()`, `amdtp_rate_table`, and memory allocation helpers.

## Integration Points
`oxfw-stream.c` uses these helpers to discover available formats, set selected formats, and infer support for rates when stream-format LIST is unavailable.

## Risks
The helpers perform manual byte-buffer construction, so offsets must match AV/C command layouts exactly. Response validation checks selected bytes only. Set-format allocates `len + 10`, so callers must provide correct format lengths.

## Test/Build Signals
No unit tests exist. Build validation comes through `snd-oxfw.o`. Runtime signals include successful format discovery, correct rate/channel constraints, and stable stream setup on devices with and without LIST support.
