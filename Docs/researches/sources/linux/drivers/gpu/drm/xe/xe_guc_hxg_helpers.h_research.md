# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_hxg_helpers.h

## Purpose
Provides inline helpers for GuC HXG message sizing, type classification, type naming, and host-origin reply encoding.

## Important APIs/Data Structures
- `hxg_sizeof(T)` computes dword size and fails compilation for non-dword-aligned objects.
- `guc_hxg_type_to_string()` returns a diagnostic name for HXG types.
- `guc_hxg_type_is_action()` and `guc_hxg_type_is_reply()` classify request/event versus reply types.
- `guc_hxg_msg_encode_success()`, `guc_hxg_msg_encode_failure()`, `guc_hxg_msg_encode_busy()`, and `guc_hxg_msg_encode_retry()` encode common host-origin replies.

## Control Flow
The inline functions use switch statements over GuC HXG type constants. Encoding helpers fill `msg[0]` with origin, type, and payload fields and return the expected message length.

## Dependencies
Depends on Linux bitfield/types and `abi/guc_messages_abi.h` for HXG constants and field masks.

## Integration Points
Used by relay handling and other GuC communication code that needs to validate or synthesize HXG messages. The helper centralizes host-origin reply construction so callers do not duplicate bitfield encoding.

## Risks
The helpers only encode the first dword for these simple reply forms; callers must supply adequate buffer length and handle any additional payload themselves. Classification must stay synchronized with GuC ABI type additions.

## Test/Build Signals
Build checks constant availability and `hxg_sizeof()` alignment assumptions. Relay KUnit and GuC CT/relay runtime paths indirectly validate type classification and reply encodings.
