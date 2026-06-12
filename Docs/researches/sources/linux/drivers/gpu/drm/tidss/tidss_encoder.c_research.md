# Research: sources/linux/drivers/gpu/drm/tidss/tidss_encoder.c

## Purpose
Creates a TIDSS encoder wrapper around a DRM bridge chain and connector, and captures downstream bus format/flags into the TIDSS CRTC state during atomic checks.

## Important APIs/Data Structures
Defines private `struct tidss_encoder` containing a DRM bridge, encoder, connector, downstream bridge, and `tidss_device`. Public API is `tidss_encoder_create`. Bridge functions are `tidss_bridge_attach` and `tidss_bridge_atomic_check`.

## Control Flow
Creation allocates a managed bridge wrapper, initializes a simple encoder, sets possible CRTCs, attaches the wrapper bridge to the encoder without a connector, initializes a bridge connector, and attaches it. Atomic check reads the next bridge input bus config when available; otherwise it uses connector display info.

## Dependencies
Uses DRM bridge, bridge connector, panel, OF, atomic helper, simple encoder, and local CRTC/driver headers.

## Integration Points
Called from `tidss_kms.c` for each active display pipe. Supplies `bus_format` and `bus_flags` consumed later by DISPC VP bus validation and timing setup.

## Risks
Displays with no bus format cause `-EINVAL`. Downstream bridge state must exist when expected. Encoder type must match the VP bus/panel type selected by KMS.

## Test/Build Signals
Successful bridge attach and connector initialization are primary runtime signals. Atomic modeset failures with "No bus_formats" point to display-info integration problems.
