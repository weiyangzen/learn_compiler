# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/vpg.h

## Purpose
`vpg.h` defines the Video Pattern Generator or Video Packet Generator interface used by stream encoders for generic packet transmission state. In this header the exposed operation is enabling or disabling the generic packet engine.

## Important APIs/Data Structures
`struct vpg` stores `vpg_funcs`, context, and instance id. `vpg_funcs` currently contains `update_generic_info_packet`, which toggles generic info packet behavior for the VPG instance.

## Control Flow
Stream encoder code can call the vtable when info packet programming needs VPG state changes. The header only declares the abstraction; specific packet content is managed by stream encoder and info-frame structures elsewhere.

## Dependencies
It includes `dc_types.h` for `dc_context` and common DC type definitions.

## Integration Points
`stream_encoder` owns a `struct vpg *`, making this header part of HDMI/DP info packet and secondary-data packet programming.

## Risks
The interface only exposes an enable flag, so packet contents and timing must be coordinated through other stream-encoder callbacks. Missing or incorrect VPG enablement can break info packets, HDR metadata, or protocol compliance.

## Test/Build Signals
Build signals include stream encoder implementation compatibility. Runtime signals include correct info packet transmission and no regressions in HDR/vendor/adaptive-sync packet behavior.
