# Research: sources/linux/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_output.c

## Purpose
`atmel_hlcdc_output.c` creates DRM output encoders for HLCDC endpoints and attaches downstream bridges described in device tree. It also records optional RGB bus-width information for CRTC output-mode negotiation.

## Important APIs/Data Structures
`struct atmel_hlcdc_rgb_output` embeds a simple DRM encoder and stores `bus_fmt`. Public APIs are `atmel_hlcdc_encoder_get_bus_fmt()` and `atmel_hlcdc_create_outputs()`.

## Control Flow
`atmel_hlcdc_create_outputs()` scans endpoint numbers, trying at least endpoints 0 through 3 and continuing while attachments succeed. `atmel_hlcdc_attach_endpoint()` obtains a bridge through `devm_drm_of_get_bridge()`, allocates a simple encoder, reads the endpoint `bus-width` into a media-bus format, sets possible CRTCs, and attaches the bridge.

## Dependencies
The file depends on Linux OF graph helpers, media bus format constants, DRM bridge/encoder/OF/simple-KMS helpers, and shared HLCDC definitions.

## Integration Points
The CRTC uses `atmel_hlcdc_encoder_get_bus_fmt()` to choose RGB444/RGB565/RGB666/RGB888 or XLCDC DPI modes. Downstream panel/bridge drivers become part of the display pipeline through `drm_bridge_attach()`.

## Risks
Invalid `bus-width` properties fail output creation. The endpoint scan policy can hide sparse high-number endpoints once a non-`ENODEV` error occurs. A missing bridge returns probe errors from the OF helper.

## Test/Build Signals
Runtime signals include successful encoder allocation, bridge attachment, and correct output mode selection for 12/16/18/24-bit RGB endpoints.
