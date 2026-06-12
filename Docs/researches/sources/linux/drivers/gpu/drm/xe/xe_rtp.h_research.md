# Research: sources/linux/drivers/gpu/drm/xe/xe_rtp.h

## Purpose
Defines the public RTP macro language and processing API for platform rule/action tables.

## Important APIs/Data Structures
- Rule macros such as `XE_RTP_RULE_PLATFORM`, `GRAPHICS_VERSION_RANGE`, `MEDIA_VERSION_RANGE`, `ENGINE_CLASS`, `FUNC`, and `OR`.
- Action macros such as `XE_RTP_ACTION_WR`, `SET`, `CLR`, `FIELD_SET`, and `WHITELIST`.
- Table helpers `XE_RTP_RULES()`, `XE_RTP_ACTIONS()`, `XE_RTP_NAME()`, `XE_RTP_ENTRY_FLAG()`, and `XE_RTP_ACTION_FLAG()`.
- `XE_RTP_PROCESS_CTX_INITIALIZER()` builds a process context from a device, GT, or engine pointer.

## Control Flow
The header has macro expansion flow rather than runtime logic: table authors define static entries, then runtime code calls `xe_rtp_process_to_sr()` or `xe_rtp_process()` to evaluate them.

## Dependencies
Includes RTP helper macros and RTP type definitions, plus Linux types/xarray. Forward-declares Xe engine, GT, and register save/restore types.

## Integration Points
Used by register workaround tables, whitelist tables, and active workaround tracking.

## Risks
The macro system supports up to 12 rules/actions in the helper expansion. Misplaced casts or missing `XE_RTP_DROP_CAST()` usage can break initializer generation. OR grouping semantics require at least one matched rule group.

## Test/Build Signals
Compiler macro expansion is the primary build signal. KUnit coverage can validate rule matching and active tracking via the exported processing functions.
