# Research: sources/linux/drivers/gpu/drm/imx/ipuv3/imx-drm-core.c

## Purpose
`imx-drm-core.c` is the component-master and DRM device core for IPUv3 i.MX graphics. It allocates/registers the DRM device, binds CRTC/output components, provides atomic check/commit policy, exposes encoder OF parsing, and manages module/platform-driver lifecycle.

## Important APIs/Data Structures
Key globals include `legacyfb_depth`, `imx_drm_mode_config_funcs`, `imx_drm_mode_config_helpers`, and `imx_drm_driver`. Exported API `imx_drm_encoder_parse_of()` computes encoder `possible_crtcs`. Internal callbacks include `imx_drm_atomic_check()`, `imx_drm_atomic_commit_tail()`, `imx_drm_dumb_create()`, `compare_of()`, `imx_drm_bind()`, `imx_drm_unbind()`, and PM suspend/resume helpers.

## Control Flow
Module init exits early under firmware-only DRM mode, otherwise registers the `imx-drm` platform driver and `ipu_drm_driver`. Platform probe calls `drm_of_component_probe()` with `compare_of()` to assemble subcomponents. Bind allocates the DRM device, initializes mode config and vblank, binds all components, validates fbdev depth, initializes polling, registers the DRM device, and starts client setup. Atomic check runs generic DRM checks, reruns modeset checks after plane callbacks may update mode flags, then calls `ipu_planes_assign_pre()`. Commit tail performs modeset disables, active-only plane commits, modeset enables, waits for flip completion, then performs deferred IPU plane disables when needed.

## Dependencies
The file depends on DRM atomic/KMS helpers, DMA GEM/fbdev helpers, component framework, OF graph matching, and IPUv3 core types. It depends on `ipuv3-plane.c` for `ipu_planes_assign_pre()` and `ipuv3-crtc.c` for `ipu_drm_driver`.

## Integration Points
The component master binds IPU CRTCs and optional bridges into one DRM device. `imx_drm_encoder_parse_of()` is used by HDMI, LVDS, TVE, and parallel display drivers. `drm->mode_config.normalize_zpos = true` supports plane z-order assumptions. Dumb buffer creation aligns pitch to hardware-required 8-pixel multiples.

## Risks
Plane atomic checks can force modesets after the first generic check, which is why modeset validation is rerun; removing that sequence would break resize/format changes. `legacyfb_depth` accepts only 16 or 32 and mutates invalid values globally. Component matching has special cases for DI and LDB device-tree topology, so changes to node naming can affect binding.

## Test/Build Signals
Build signals include exported `imx_drm_encoder_parse_of()` for optional modules and linked `ipu_drm_driver`. Runtime signals include successful component binding, `imx-drm` DRM registration, fbdev setup at requested legacy depth, PRE assignment success for tiled buffers, and correct deferred plane disable behavior on active plane resizing or format changes.
