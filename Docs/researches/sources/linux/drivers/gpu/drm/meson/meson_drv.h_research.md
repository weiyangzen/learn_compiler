# Research: sources/linux/drivers/gpu/drm/meson/meson_drv.h

## Purpose
`meson_drv.h` defines the shared private state and SoC identification structures for the Amlogic Meson DRM driver.

## Important APIs/Data Structures
`enum vpu_compatible` identifies GXBB, GXL, GXM, and G12A VPU families. Encoder indices identify CVBS, HDMI, DSI, and the array limit. `struct meson_drm_match_data` carries compatible-family and AFBCD ops. `struct meson_drm_soc_limits` stores package/SOC constraints such as max HDMI PHY frequency.
`struct meson_drm` is the central shared state: device, compatibility, VPU MMIO, HHI regmap, IRQ, canvas IDs, DRM/CRTC/plane pointers, encoder pointers, limits, staged VIU/OSD/VD1/scaler/AFBC/RDMA/VENC state, and current AFBCD configuration.
`meson_vpu_is_compatible()` is an inline helper for family checks.

## Control Flow
The header has no executable flow beyond the inline compatibility check. Runtime code fills `struct meson_drm` during driver bind and submodules stage or consume fields during atomic commits and IRQ handling.

## Dependencies
It depends on Linux device, OF, and regmap types plus forward declarations for DRM objects and Meson AFBCD ops. It is included throughout the Meson DRM driver.

## Integration Points
The structure is the shared contract among `meson_drv.c`, `meson_crtc.c`, plane/overlay, encoders, VIU/VPP/VENC/VCLK/RDMA, and AFBCD code. Most display programming is staged in `priv->viu` and committed later by the CRTC IRQ path.

## Risks
The shared state is large and mutable across many modules, so field ownership and update timing are implicit. Staged register fields must be kept consistent with commit flags. Family-specific behavior depends on correct `compat` and AFBCD ops assignment from OF match data. Changes to this structure can have wide rebuild and behavioral impact.

## Test/Build Signals
Build signals include all Meson DRM objects compiling against the shared state. Runtime validation includes correct SoC-family branches, successful AFBCD operation selection, staged plane values reaching CRTC IRQ commits, and encoder/CRTC/plane pointers being initialized before use.
