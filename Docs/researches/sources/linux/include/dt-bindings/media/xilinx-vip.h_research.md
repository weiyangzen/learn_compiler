# Research: sources/linux/include/dt-bindings/media/xilinx-vip.h

## Purpose
This header defines Xilinx Video IP AXI4-Stream video format codes for device-tree bindings.

## Important APIs/Data Structures
It exports `XVIP_VF_YUV_422`, `XVIP_VF_YUV_444`, `XVIP_VF_RBG`, `XVIP_VF_YUV_420`, `XVIP_VF_YUVA_422`, `XVIP_VF_YUVA_444`, `XVIP_VF_RGBA`, `XVIP_VF_YUVA_420`, `XVIP_VF_MONO_SENSOR`, `XVIP_VF_CUSTOM2`, `XVIP_VF_CUSTOM3`, `XVIP_VF_CUSTOM4`, among 16 exported constants/macros for YUV, RGB, alpha/depth variants, monochrome sensor data, and custom video formats.

## Control Flow
There is no executable logic. The device-tree compiler expands the symbolic media constants into endpoint or device properties, and the relevant V4L2/media bridge, receiver, decoder, or ISP driver parses those values during probe and pipeline setup.

## Dependencies
It has no include dependencies and follows the Xilinx AXI4-Stream Video IP format code space.

## Integration Points
Xilinx video pipeline DTS nodes use these format IDs in IP core configuration properties parsed by Xilinx media drivers.

## Risks
The symbol `XVIP_VF_RBG` reflects the existing binding spelling. Renaming it to RGB would break consumers; using the wrong format code changes pixel interpretation across the pipeline.

## Test/Build Signals
Build signals include dtc preprocessing and `make dtbs_check` for DTS files using these constants. Runtime validation should confirm media entity probe, graph link creation, negotiated bus formats, and actual video/audio capture or display behavior on hardware.
