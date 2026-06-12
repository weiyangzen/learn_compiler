# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_v4l2.h

## Purpose
Declares the small public interface from AtomISP V4L2/PCI setup code to the rest of the driver.

## Important APIs/Data Structures
Forward-declares `atomisp_video_pipe`, `v4l2_device`, `atomisp_device`, and `firmware`. Declares video initialization/unregistration, firmware loading, CSI lane configuration, and device-node registration APIs.

## Control Flow
No executable flow. The function contracts are implemented in `atomisp_v4l2.c` and called during module setup and media graph construction.

## Dependencies
Uses only forward declarations, keeping include weight low for internal AtomISP headers such as `atomisp_subdev.h`.

## Integration Points
Included by subdevice and other AtomISP modules that need to initialize video nodes, request firmware, or finalize media-device exposure.

## Risks
Because it exposes probe-time helpers, signature drift must stay synchronized with `atomisp_v4l2.c`. Forward declarations hide required ownership rules; callers must know object lifetime from implementation context.

## Test/Build Signals
Compilation catches signature mismatches. Runtime evidence is successful video-device initialization and media-node registration.
