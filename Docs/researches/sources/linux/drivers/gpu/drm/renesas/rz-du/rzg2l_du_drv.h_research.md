# Research: sources/linux/drivers/gpu/drm/renesas/rz-du/rzg2l_du_drv.h

## Purpose
This header defines the top-level RZ/G2L DU device model, output enumeration, route metadata, and device limits shared by the DU driver objects.

## Important APIs and Data Structures
`enum rzg2l_du_output` defines DSI0 and DPAD0 outputs. `struct rzg2l_du_output_routing` maps an output to possible CRTC bits and a DT port number. `struct rzg2l_du_device_info` packages channel and route data per SoC. `struct rzg2l_du_device` embeds the DRM device, MMIO base, CRTC array, VSP array, and model info. `to_rzg2l_du_device()` converts from DRM device to private object.

## Control Flow
Only inline conversion and function declaration are present. Runtime use occurs in probe, KMS, CRTC, VSP, and encoder files.

## Dependencies
It depends on Linux kernel and DRM device declarations plus local CRTC and VSP headers.

## Integration Points
All RZ/G2L DU files share this header as the ownership boundary for device state. KMS reads route metadata, VSP and CRTC store back-pointers, and driver probe initializes the private object.

## Risks
The maximum counts are fixed to one CRTC, one VSP, and one DSI. Expanding hardware support beyond that requires careful changes to arrays, DT parsing, and routing assumptions.

## Test and Build Signals
Compile coverage comes from every RZ/G2L DU object. Runtime signals include correct route selection and one-to-one association of the single CRTC and VSP.
