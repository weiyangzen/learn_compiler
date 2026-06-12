# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_plane.c

## Purpose
`dpu_plane.c` implements DPU DRM plane behavior. It validates plane state, prepares framebuffers, assigns SSPP resources, splits wide planes, manages multirect sharing, programs SSPP/scaler/CSC/QoS/VBIF state during atomic updates, handles color fill/error fill, and initializes DRM plane objects.

## Important APIs/Data Structures
Public functions include `dpu_plane_init()`, `dpu_plane_init_virtual()`, `dpu_assign_plane_resources()`, `dpu_plane_flush()`, `dpu_plane_set_error()`, and debug-only `dpu_plane_danger_signal_ctrl()`. Internal `struct dpu_plane` wraps `struct drm_plane` and stores fixed pipe ID, color fill, error state, RT/NRT state, and catalog pointer. Plane private atomic state is `struct dpu_plane_state` from the header.

## Control Flow
Atomic check first validates DRM plane state without SSPP assignment, calculates stage from normalized zpos, validates framebuffer layout/pitches, and marks resource reallocation when geometry or format changes. Resource assignment either uses fixed SSPP objects or reserves SSPPs dynamically for virtual planes, splitting planes by mixer region, max linewidth, and clock limit. Atomic update programs addresses, rects, scaler/pixel extension, multirect mode, format, CDP, QoS LUTs, OT limits, and QoS remap, then updates bandwidth/clock accounting.

## Dependencies
The file depends on DRM atomic/helper APIs, framebuffer damage helpers, MSM framebuffer/format APIs, DPU KMS/RM/CRTC/VBIF/hardware SSPP utilities, UBWC definitions, tracepoints, and catalog performance limits.

## Integration Points
KMS creates planes from catalog SSPPs or as virtual planes. CRTC atomic flow calls `dpu_assign_plane_resources()` and plane helper callbacks. SSPP hardware wrappers receive programming through `struct dpu_hw_sspp_ops`; VBIF helpers receive OT/QoS requests; CRTC/encoder composition later flushes staged hardware.

## Risks
Plane splitting and multirect sharing are complex and depend on geometry, UBWC tile height, scaler availability, YUV/rotation constraints, and virtual-plane ordering. QoS config leaves `danger_safe_en` implicit unless initialized by all paths, so caller-side struct initialization matters. Inline rotation is only valid for supported UBWC formats and dimensions.

## Test/Build Signals
Build signals include DRM helper compatibility and all DPU helper symbols resolving. Runtime signals include successful primary/overlay/cursor scanout, scaling, YUV CSC, UBWC, inline rotation, wide-plane split, multirect parallel/time-mux sharing, color fill, framebuffer prepare/cleanup, and correct bandwidth/clock accounting.
