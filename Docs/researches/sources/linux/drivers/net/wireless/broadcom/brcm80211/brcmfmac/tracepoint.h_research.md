# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/tracepoint.h

## Purpose
`tracepoint.h` declares brcmfmac trace events for errors, debug messages, hexdumps, BCDC headers, and SDPCM headers. It also supplies no-op inline trace functions when tracing support is not configured.

## Important APIs/Data Structures
- `TRACE_SYSTEM brcmfmac` groups all events under the brcmfmac tracing subsystem.
- `TRACE_EVENT(brcmf_err)` records function name and formatted error text.
- `TRACE_EVENT(brcmf_dbg)` records debug level, function name, and formatted debug text.
- `TRACE_EVENT(brcmf_hexdump)` records a data pointer, length, and dynamic byte array.
- `TRACE_EVENT(brcmf_bcdchdr)` decodes BCDC header fields and captures signal bytes.
- `TRACE_EVENT(brcmf_sdpcm_hdr)` captures RX/TX/glom SDPCM header bytes and reports length/sequence.

## Control Flow
The header is processed in two modes. Without `CONFIG_BRCM_TRACING`, it undefines trace macros and replaces events with static inline no-op functions so callers can compile unconditionally. With tracing enabled and `CREATE_TRACE_POINTS` set by `tracepoint.c`, the Linux trace framework expands the event definitions and includes `trace/define_trace.h`.

## Dependencies
It depends on Linux types and tracepoint infrastructure. Event payload interpretation depends on BCDC and SDPCM header layouts from the corresponding protocol/bus code, with local fallback definitions for `SDPCM_RX`, `SDPCM_TX`, and `SDPCM_GLOM`.

## Integration Points
- Included by `tracepoint.c` to instantiate events.
- Included by brcmfmac code paths that call `trace_brcmf_err`, `trace_brcmf_dbg`, `trace_brcmf_hexdump`, `trace_brcmf_bcdchdr`, or `trace_brcmf_sdpcm_hdr`.
- Complements `debug.h` logging by making selected diagnostics available through kernel tracing.

## Risks
- Trace events copy dynamic arrays based on header fields, so callers must pass buffers large enough for the decoded lengths.
- The BCDC event derives signal length from byte 3 of the passed data; malformed or short buffers could lead to invalid trace reads.
- Macro fallback behavior must stay compatible with the Linux tracepoint API to avoid build differences between tracing and non-tracing configs.

## Test/Build Signals
Builds with and without `CONFIG_BRCM_TRACING` are both important: non-tracing should compile no-op inline functions, while tracing should instantiate all events through `tracepoint.c`. Runtime validation comes from enabling brcmfmac trace events and observing error/debug/header/hexdump records.
