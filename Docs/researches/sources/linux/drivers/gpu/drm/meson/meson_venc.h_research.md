# Research: sources/linux/drivers/gpu/drm/meson/meson_venc.h

## Purpose
`meson_venc.h` exposes the Meson video-encoder programming interface to the rest of the DRM driver. It defines encoder mode identifiers, the CVBS ENCI timing/profile structure, exported PAL/NTSC profiles, HDMI capability helpers, mode-set entry points, field-polarity access, vsync control, and global VENC initialization.

## Important APIs/Data Structures
- Mode enum values identify no output, CVBS PAL, CVBS NTSC, HDMI, and MIPI DSI states.
- `struct meson_cvbs_enci_mode` stores ENCI CVBS timing, Macrovision amplitude, filter/video mode, VFIFO windowing, color controls, and analog sync adjustment fields.
- HDMI helpers: `meson_venc_hdmi_supported_mode()`, `meson_venc_hdmi_supported_vic()`, and `meson_venc_hdmi_venc_repeat()`.
- Mode-set helpers: `meson_venci_cvbs_mode_set()`, `meson_venc_hdmi_mode_set()`, and `meson_venc_mipi_dsi_mode_set()`.
- Lifecycle helpers: `meson_encl_load_gamma()`, `meson_venc_enable_vsync()`, `meson_venc_disable_vsync()`, and `meson_venc_init()`.

## Control Flow
The header itself contains no executable flow. It defines the contract used by higher-level Meson DRM components: validate/select a display mode, call the appropriate encoder mode-set function, optionally load ENCL gamma, enable vsync, and initialize or shut down encoders through `meson_venc_init()`.

## Dependencies
The header forward-declares `struct drm_display_mode` and relies on `struct meson_drm` being visible to includers before use. It returns DRM mode status values, so includers need DRM mode-status definitions in scope. The implementation depends on Meson register and VPP internals, but this header intentionally hides those details.

## Integration Points
Connector, bridge, CRTC, and interrupt code can include this header to configure encoder hardware without directly touching ENCI/ENCP/ENCL registers. The CVBS profile objects provide shared timing constants for analog output selection.

## Risks
- Function declarations are only useful if the implementation provides visible definitions. `meson_venci_get_field()` is declared here and implemented in `meson_venc.c`, but the implementation is not exported like several other VENC helpers.
- Callers must respect `struct meson_cvbs_enci_mode` field semantics; the structure is a direct register-programming profile rather than a normalized timing model.
- The mode enum is stateful and tied to `priv->venc.current_mode`; incorrect state tracking can skip necessary reprogramming.

## Test/Build Signals
Build validation should catch missing declarations and type mismatches between the header and `meson_venc.c`. Runtime validation is indirect: HDMI/CVBS/DSI users of these prototypes should modeset cleanly and should not hit unresolved symbol issues when Meson DRM is built as modules.
