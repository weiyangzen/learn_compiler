# Research: sources/linux/include/drm/intel/i915_hdcp_interface.h

## Purpose
Defines Intel HDCP 2.x service interfaces and packed HECI/GSC message layouts used to authenticate wired displays through ME/GSC firmware.

## Important APIs/Data Structures
Important types include HDCP port/protocol/DDI/transcoder enums, `struct hdcp_port_data`, `struct i915_hdcp_ops`, `struct i915_hdcp_arbiter`, firmware status and command enums, `struct hdcp_cmd_header`, `struct hdcp_port_id`, and packed `wired_cmd_*` request/response records for AKE, LC, SKE, repeater, stream-management, and session close.

## Control Flow
The authentication flow starts with `initiate_hdcp2_session`, verifies receiver certificate and H-prime, stores pairing info when needed, performs locality check, obtains session keys, enables authentication, optionally verifies repeater topology and stream readiness, then closes the session on teardown.

## Dependencies
Depends on mutex/device types and DRM HDCP protocol structures from `<drm/display/drm_hdcp.h>`. The packed message records use firmware-defined little-endian fields and HDCP constants.

## Integration Points
Integrates the i915 display HDCP state machine with firmware-backed cryptographic services exposed by MEI or GSC. `i915_hdcp_arbiter` protects the provider device and ops pointer shared with the display driver.

## Risks
The layouts and buffer-length constants are firmware ABI. Wrong port IDs, transcoder mappings, stream counts, endian handling, or message sizes can cause authentication failures or firmware rejection.

## Test/Build Signals
Build signals are structure/prototype consistency with HDCP implementation files. Runtime signals include firmware status codes, successful AKE/LC/SKE command responses, repeater topology validation, and clean session close on disconnect or failure.
