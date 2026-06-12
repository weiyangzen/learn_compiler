# Research: sources/linux/drivers/gpu/drm/logicvc/logicvc_interface.c

## Purpose
Implements the output side of LogiCVC KMS: encoder, optional connector, panel/bridge discovery, connector mode retrieval, and video output enable/disable.

## Important APIs/Data Structures
Key APIs are `logicvc_interface_init()` and `logicvc_interface_attach_crtc()`. Static helpers map LogiCVC display-interface config to DRM encoder and connector types and decide whether a native connector should be created.

## Control Flow
Initialization allocates an interface, finds a panel or bridge from OF graph, creates an encoder, creates and attaches a connector for native connectors or panels, attaches a bridge when present, and stores the interface on the driver state. Encoder enable sets the video-enable power bit and prepares/enables any panel; disable powers the panel down.

## Dependencies
Depends on DRM bridge, connector, encoder, panel, OF helpers, atomic connector helpers, and LogiCVC registers/config.

## Integration Points
Called from `logicvc_drm_probe()` after CRTC creation. `logicvc_interface_attach_crtc()` sets encoder possible CRTCs based on the single LogiCVC CRTC.

## Risks
Native connector mode retrieval is not implemented except for panel-backed modes; it warns and returns no modes. Panel prepare/enable return values are ignored here. Unsupported display interfaces map to `DRM_MODE_ENCODER_NONE` or unknown connector type.

## Test/Build Signals
Build signal is successful KMS object creation. Runtime signals include panel/bridge probe success, connector modes appearing, and the video output enable bit being asserted on encoder enable.
