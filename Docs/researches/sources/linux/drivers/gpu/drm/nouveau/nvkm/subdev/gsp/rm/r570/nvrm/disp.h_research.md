# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/disp.h

## Purpose
Captures R570 display-control ABI definitions for querying display topology, connector state, DP/DFP capabilities, backlight, display push buffers, and DP stream/audio control through RM.

## Important APIs/Data Structures
Defines command IDs such as `NV0073_CTRL_CMD_SYSTEM_GET_SUPPORTED`, `NV0073_CTRL_CMD_SPECIFIC_GET_CONNECTOR_DATA`, `NV0073_CTRL_CMD_DP_GET_CAPS`, `NV0073_CTRL_CMD_SYSTEM_GET_CONNECT_STATE`, `NV0073_CTRL_CMD_DFP_GET_INFO`, and `NV2080_CTRL_INTERNAL_DISPLAY_CHANNEL_PUSHBUFFER_PARAMS`. Data structures include connector, DP caps, DFP info, active display, brightness, indexed link rate, stream config, and channel DMA allocation parameters.

## Control Flow
There is no local control flow. Display code populates these structs, invokes RM control RPCs, and decodes flag fields such as DP versions, UHBR support, lane counts, signal type, HDMI capability, dynamic mux capability, and link bandwidth.

## Dependencies
Depends on `nvrm/nvtypes.h` and generated RM bitfield encodings. It is coupled to display code that understands NV0073/NV2080 control classes.

## Integration Points
Integrates with Nouveau display and GSP RM display paths that need firmware-owned display state while preserving local DRM/KMS abstractions.

## Risks
Display capability flags are dense and easy to misread. Repeated or overlapping command definitions must remain byte-for-byte compatible with firmware. A wrong field can mis-advertise DP rates, DSC support, connector state, or backlight scale.

## Test/Build Signals
Build signals are successful compilation of display RM users. Runtime signals include correct connector detection, DP link training capability selection, backlight control, audio mute handling, and display channel pushbuffer setup.
