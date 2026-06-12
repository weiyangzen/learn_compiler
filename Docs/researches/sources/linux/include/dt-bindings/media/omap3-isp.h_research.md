# Research: sources/linux/include/dt-bindings/media/omap3-isp.h

## Purpose
This header defines OMAP3 ISP CSI PHY type constants for camera endpoint device-tree bindings.

## Important APIs/Data Structures
It exports `OMAP3ISP_PHY_TYPE_COMPLEX_IO`, `OMAP3ISP_PHY_TYPE_CSIPHY` to distinguish the complex IO PHY from the CSIPHY variant.

## Control Flow
There is no executable logic. The device-tree compiler expands the symbolic media constants into endpoint or device properties, and the relevant V4L2/media bridge, receiver, decoder, or ISP driver parses those values during probe and pipeline setup.

## Dependencies
It has no include dependencies.

## Integration Points
OMAP3 camera DTS endpoint nodes use these constants in ISP PHY configuration properties consumed by the OMAP3 ISP driver.

## Risks
Selecting the wrong PHY type can make the camera pipeline probe but fail to receive sensor data.

## Test/Build Signals
Build signals include dtc preprocessing and `make dtbs_check` for DTS files using these constants. Runtime validation should confirm media entity probe, graph link creation, negotiated bus formats, and actual video/audio capture or display behavior on hardware.
