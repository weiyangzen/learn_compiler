# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vkms.c

## Purpose
`amdgpu_vkms.c` implements AMDGPU's in-driver virtual KMS display block. It provides an atomic KMS path for devices or configurations where real display hardware is absent, disabled, unsuitable, virtualized, or not yet usable. The file registers a DCE-class AMD IP block that creates virtual CRTCs, connectors, encoders, planes, modes, framebuffer pinning, and simulated vblank delivery.

## Important APIs/Data Structures
- `amdgpu_vkms_ip_block` exposes the block as `AMD_IP_BLOCK_TYPE_DCE` with `amdgpu_vkms_ip_funcs`.
- `amdgpu_vkms_mode_funcs` wires framebuffer creation and atomic check/commit into DRM helpers.
- `amdgpu_vkms_crtc_funcs`, `amdgpu_vkms_crtc_helper_funcs`, `amdgpu_vkms_connector_funcs`, `amdgpu_vkms_conn_helper_funcs`, `amdgpu_vkms_plane_funcs`, and `amdgpu_vkms_primary_helper_funcs` form the DRM object operation tables.
- `amdgpu_vkms_formats` supports only `DRM_FORMAT_XRGB8888`.
- The implementation uses `struct amdgpu_vkms_output` from the header as the CRTC/encoder/connector aggregate.

## Control Flow
Software initialization allocates `adev->amdgpu_vkms_output`, configures DRM mode limits and mode functions, creates display properties, initializes one output per `adev->mode_info.num_crtc`, initializes vblank support, starts KMS polling, and marks mode config initialized. Each output allocates a primary plane, initializes a CRTC, connector, virtual encoder, and attaches them together.

Vblank is simulated with an hrtimer stored in `amdgpu_crtc::vblank_timer`. Enabling vblank calculates timestamp constants, sets `period_ns` from the DRM vblank frame duration, and starts the timer. The timer forwards itself, calls `drm_crtc_handle_vblank`, and stops when vblank is disabled. Atomic flush arms or sends pending vblank events under `event_lock`.

Plane preparation reserves the framebuffer BO, reserves fence slots, chooses a display domain, enforces contiguous VRAM, pins the BO, allocates GART backing, stores the GPU address in the AMD framebuffer, and holds a BO reference. Cleanup reverses this with reserve, unpin, unreserve, and unref.

Hardware initialization disables legacy DCE blocks on older ASIC families where needed. Suspend and resume use DRM mode config helper suspend/resume, with resume also re-running virtual hardware init.

## Dependencies
The file depends on DRM atomic helpers, DRM vblank, DRM GEM framebuffer helpers, AMDGPU BO/display helpers, ASIC-specific DCE disable routines, and AMD IP block registration. It includes conditional SI/CIK support and always includes DCE 10 handling.

## Integration Points
This virtual display block plugs into `adev_to_drm(adev)->mode_config`, `adev->mode_info`, DRM KMS polling, DRM vblank initialization, AMDGPU framebuffer creation, and the AMD IP block lifecycle. Its BO pinning path integrates with TTM/AMDGPU memory placement and display-supported domain selection.

## Risks
Framebuffer BO pin/unpin reference handling must stay balanced across atomic state transitions. The hrtimer timestamp path depends on DRM vblank semantics and can produce warnings if timer forwarding overruns or timestamps match stale vblank time. Error unwinding in output creation and software init is partial; failures after earlier outputs are initialized rely on later mode-config cleanup by callers. The plane check requires visible fullscreen primary planes and no scaling, so future display features need explicit relaxation.

## Test/Build Signals
Build coverage requires `CONFIG_DRM_AMDGPU` and optionally SI/CIK conditionals. Runtime signals include virtual connector mode enumeration, successful `drm_vblank_init`, atomic modeset/pageflip operation, vblank event delivery, framebuffer pinning/unpinning, suspend/resume paths, and absence of hrtimer overrun or BO reserve/pin errors.
