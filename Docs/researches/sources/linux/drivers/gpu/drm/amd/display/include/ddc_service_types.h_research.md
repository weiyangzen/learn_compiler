# Research: sources/linux/drivers/gpu/drm/amd/display/include/ddc_service_types.h

## Purpose
Defines DDC/DDC-service result codes, service types, DisplayPort branch/device IDs, PSR-related DPCD offsets, sink capability storage, and AV sync data structures.

## Important APIs/Data Structures
Constants identify known DP branch and device IDs plus PSR active-vtotal offsets. Enums are `ddc_result` and `ddc_service_type`. `struct display_sink_capability` stores dongle, downstream, audio/video latency, HDMI, spread-spectrum, DP link, transaction, and signal capabilities. `struct av_sync_data` stores raw DPCD audio/video latency bytes.

## Control Flow
No executable flow. The header defines data exchanged by DDC service and link capability probing code.

## Dependencies
It references types from other display headers, including `enum display_dongle_type`, `enum dc_color_depth`, `enum ddc_transaction_type`, and `enum signal_type`, without including them directly in this file.

## Integration Points
DDC and link management code use these definitions to classify sink/dongle behavior, store capabilities queried over DDC/AUX, and apply latency or PSR-related settings.

## Risks
There is a typo-like enum name `DDC_RESULT_SUCESSFULL`, which is likely ABI/API-stable despite spelling. Missing includes can make this header order-dependent. Device ID constants and capability fields must stay aligned with sink quirk handling.

## Test/Build Signals
Build signals include availability of referenced display enums in include order. Runtime signals include correct DDC error classification, dongle handling, DP link capability storage, AV sync interpretation, and PSR active-vtotal behavior.
