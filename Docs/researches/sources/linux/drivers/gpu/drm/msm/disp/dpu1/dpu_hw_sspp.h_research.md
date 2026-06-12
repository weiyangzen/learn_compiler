# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_sspp.h

## Purpose
`dpu_hw_sspp.h` defines the source pipe hardware interface used by DPU planes. It declares flags, multirect modes, filter enums, scaling/pixel-extension inputs, software pipe descriptors, operation callbacks, and the SSPP constructor.

## Important APIs/Data Structures
Important flags include flip, source-rotated, rotation, and solid-fill bits. `enum dpu_sspp_multirect_index` and `enum dpu_sspp_multirect_mode` describe solo, rect0/rect1, parallel, and time-multiplex modes. `struct dpu_sw_pipe_cfg` holds source/destination rectangles and rotation. `struct dpu_sw_pipe` links a software pipe to a hardware SSPP and multirect state. `struct dpu_hw_sspp_ops` exposes format, rect, pixel extension, source address, CSC, solid fill, multirect, QoS, scaler, CDP, and clock-control callbacks.

## Control Flow
The header contains one inline helper, `dpu_hw_setup_rects_impl()`, which encodes source/destination rectangle positions and sizes into hardware register values. Other behavior is implemented in `dpu_hw_sspp.c` and `dpu_hw_sspp_v13.c`.

## Dependencies
It includes DPU catalog and MDSS definitions, shared utility structs, and DPU format definitions. It also depends on DRM rectangle helpers through included types.

## Integration Points
Planes own `struct dpu_sw_pipe` and `struct dpu_sw_pipe_cfg` arrays in their private state and call these ops during atomic update. Resource manager returns `struct dpu_hw_sspp` instances. v13-specific code reuses the common helper declarations.

## Risks
Callers must respect pitch limits, multirect constraints, and optional ops. The inline rectangle helper assumes integer DRM rectangles are already validated and clipped. Feature bits in the catalog determine which callbacks exist.

## Test/Build Signals
Compile signals include all plane and SSPP implementation users. Runtime signals include correct rectangle programming, source address programming, multirect state, scaler setup, and no null callback use for unsupported features.
