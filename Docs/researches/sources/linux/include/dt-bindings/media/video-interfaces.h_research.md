# Research: sources/linux/include/dt-bindings/media/video-interfaces.h

## Purpose
This header defines common media bus type, CSI-2 C-PHY line-order, and pixel-clock sampling constants for video endpoint bindings.

## Important APIs/Data Structures
It exports `MEDIA_BUS_TYPE_CSI2_CPHY`, `MEDIA_BUS_TYPE_CSI1`, `MEDIA_BUS_TYPE_CCP2`, `MEDIA_BUS_TYPE_CSI2_DPHY`, `MEDIA_BUS_TYPE_PARALLEL`, `MEDIA_BUS_TYPE_BT656`, `MEDIA_BUS_CSI2_CPHY_LINE_ORDER_ABC`, `MEDIA_BUS_CSI2_CPHY_LINE_ORDER_ACB`, `MEDIA_BUS_CSI2_CPHY_LINE_ORDER_CBA`, `MEDIA_PCLK_SAMPLE_FALLING_EDGE`, `MEDIA_PCLK_SAMPLE_RISING_EDGE`, `MEDIA_PCLK_SAMPLE_DUAL_EDGE`, among 15 exported constants/macros. Bus types cover CSI-2 C-PHY, CSI-1, CCP2, CSI-2 D-PHY, parallel, and BT.656; C-PHY constants encode all ABC line-order permutations; PCLK constants encode falling, rising, and dual-edge sampling.

## Control Flow
There is no executable logic. The device-tree compiler expands the symbolic media constants into endpoint or device properties, and the relevant V4L2/media bridge, receiver, decoder, or ISP driver parses those values during probe and pipeline setup.

## Dependencies
It has no include dependencies and is shared across many media endpoint bindings.

## Integration Points
Camera/display bridge DTS graph endpoints include these constants in bus-type, data-lane, line-order, and pclk-sample properties consumed by V4L2/media drivers.

## Risks
The values describe electrical protocol and sampling. Incorrect bus type or clock edge can produce a valid media graph with no stable video stream.

## Test/Build Signals
Build signals include dtc preprocessing and `make dtbs_check` for DTS files using these constants. Runtime validation should confirm media entity probe, graph link creation, negotiated bus formats, and actual video/audio capture or display behavior on hardware.
