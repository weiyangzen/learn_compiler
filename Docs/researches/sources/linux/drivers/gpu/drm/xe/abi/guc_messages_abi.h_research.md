# Research: sources/linux/drivers/gpu/drm/xe/abi/guc_messages_abi.h

## Purpose
This header defines the generic GuC HXG message format used by CTB, MMIO, and relay transports. It specifies origins, message types, request/event/response layouts, failure codes, and field masks.

## Important APIs/data structures
- `GUC_HXG_MSG_0_ORIGIN`, `GUC_HXG_MSG_0_TYPE`, `GUC_HXG_MSG_0_AUX`, and `GUC_HXG_MSG_n_PAYLOAD` define common dword-zero and payload fields.
- Origin constants distinguish host and GuC.
- Type constants cover request, event, fast request, busy, retry, response failure, and response success.
- `GUC_HXG_REQUEST_MSG_*`, `GUC_HXG_EVENT_MSG_*`, `GUC_HXG_FAILURE_MSG_*`, and `GUC_HXG_RESPONSE_MSG_*` define specialized message layouts.

## Control flow
There is no executable logic. Callers encode dword zero with origin/type/action or response metadata, then append payload dwords according to the selected HXG type. Receivers branch first on origin and type, then decode request action, event action, or response data.

## Dependencies
The file has no includes. It is intentionally foundational and is included by CTB, relay, and GuC action ABI headers.

## Integration points
All listed GuC ABI action headers use these masks and length definitions. CTB and MMIO communication paths use the generic HXG format to avoid per-transport message encodings.

## Risks
The dword-zero bit allocation is shared across every GuC message. Confusing `REQUEST`, `FAST_REQUEST`, and `EVENT` lengths or using request payload macros for response payloads can cause off-by-one parsing. Busy and retry response types require caller retry policy.

## Test/build signals
Build coverage is broad through GuC CTB/MMIO users. Runtime signals are correctly decoded action IDs, successful request/response matching, and proper handling of busy, retry, failure, and success response types.
