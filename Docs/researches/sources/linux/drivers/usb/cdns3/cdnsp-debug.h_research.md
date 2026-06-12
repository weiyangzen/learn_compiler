# Research: sources/linux/drivers/usb/cdns3/cdnsp-debug.h

## Purpose
This header provides inline stringification and decode helpers for the CDNSP device-side controller. It turns TRB completion codes, TRB types, ring types, slot contexts, port status registers, and endpoint contexts into readable strings used primarily by tracing and diagnostics.

## Important APIs/Data Structures
Key helpers include `cdnsp_trb_comp_code_string()`, `cdnsp_trb_type_string()`, `cdnsp_ring_type_string()`, `cdnsp_slot_state_string()`, `cdnsp_decode_trb()`, `cdnsp_decode_slot_context()`, `cdnsp_decode_portsc()`, and `cdnsp_decode_ep_context()`. They interpret constants and fields from CDNSP TRBs, endpoint contexts, slot contexts, port state registers, and ring types.

## Control Flow
Most helpers are switch-based decoders. `cdnsp_decode_trb()` is the richest path: it derives endpoint ID, endpoint number, TRB type, and then formats type-specific fields for link, transfer event, command completion, setup/data/status/control, normal/isoc/no-op, slot, address, configure, reset, set-dequeue, NRDY, and fallback raw TRBs. Context decoders combine bit extraction with formatted summaries.

## Dependencies
This header relies on CDNSP register, context, TRB, completion-code, and endpoint-state macros defined in `cdnsp-gadget.h`. It also relies on kernel formatting helpers such as `scnprintf()`, `sprintf()`, and `pr_info()`.

## Integration Points
Tracepoint definitions use these helpers to turn raw hardware state into trace strings. They are also useful wherever driver diagnostics need to print a compact view of controller state without duplicating bitfield decode logic.

## Risks
The helpers assume that the numeric constants match controller hardware definitions. Some functions return pointers to static buffers, which is suitable for immediate trace formatting but not for persistent storage or concurrent independent use. `cdnsp_decode_trb()` warns if the caller-provided buffer may be truncated.

## Test/Build Signals
Build success validates that every referenced TRB, completion, endpoint, and port macro exists. Runtime trace logs containing readable TRB/context/port names instead of raw numbers are the main behavioral signal. Coverage should include command completions, transfer completions, EP context traces, and port link-state changes.
