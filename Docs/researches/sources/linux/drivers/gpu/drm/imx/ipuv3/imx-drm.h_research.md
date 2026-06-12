# Research: sources/linux/drivers/gpu/drm/imx/ipuv3/imx-drm.h

## Purpose
`imx-drm.h` defines shared IPUv3 DRM state and function declarations used by the core, CRTC, plane, and output drivers. It is the internal ABI for bus format/flag propagation into IPU DI programming and PRE assignment.

## Important APIs/Data Structures
`struct imx_crtc_state` extends `struct drm_crtc_state` with `bus_format`, `bus_flags`, `di_hsync_pin`, and `di_vsync_pin`. `to_imx_crtc_state()` converts base CRTC state to this extended type. The header declares `imx_drm_encoder_parse_of()` and `ipu_planes_assign_pre()`, and exposes `ipu_drm_driver`.

## Control Flow
The header itself has no runtime flow. Its state extension is allocated and duplicated by `ipuv3-crtc.c`; output drivers populate it during encoder or bridge atomic checks; CRTC mode programming consumes it in `ipu_crtc_mode_set_nofb()`.

## Dependencies
The header forward-declares DRM and device-tree types and expects source files to include the relevant DRM headers. It depends conceptually on IPUv3 CRTC code using `struct imx_crtc_state` instead of plain `drm_crtc_state`.

## Integration Points
HDMI, LDB, TVE, and parallel display drivers write bus format, bus flags, and DI sync pins into `imx_crtc_state`. `ipuv3-crtc.c` reads those fields to configure `ipu_di_signal_cfg` and DC sync. `imx-drm-core.c` calls `ipu_planes_assign_pre()` through this declaration.

## Risks
Any CRTC state allocation path that does not allocate `struct imx_crtc_state` would make `to_imx_crtc_state()` unsafe. Bus-format values must be compatible with IPU DC/DI expectations; output drivers are responsible for translating their downstream bridge formats into IPU input formats.

## Test/Build Signals
Compile-time signals include all users agreeing on the extended CRTC state layout. Runtime signals include correct bus format propagation from output bridge atomic checks to IPU DI programming and successful PRE assignment during global atomic checks.
