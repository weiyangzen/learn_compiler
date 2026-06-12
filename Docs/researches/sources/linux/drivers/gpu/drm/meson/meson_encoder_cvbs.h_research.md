# Research: sources/linux/drivers/gpu/drm/meson/meson_encoder_cvbs.h

## Purpose

This header declares the CVBS encoder interface and the public fixed-mode table used by the Meson DRM driver. It connects composite display modes with ENCI timing descriptors.

## Important APIs/Data Structures

- `struct meson_cvbs_mode` pairs a `struct meson_cvbs_enci_mode *enci` with a `struct drm_display_mode`.
- `MESON_CVBS_MODES_COUNT` is fixed at 2.
- `meson_cvbs_modes` is exported from `meson_encoder_cvbs.c` for PAL/NTSC mode discovery.
- `meson_encoder_cvbs_probe()` creates the CVBS encoder/bridge/connector path.
- `meson_encoder_cvbs_remove()` removes the registered bridge.

## Control Flow

The header itself has no logic. The probe function is called from Meson DRM device setup when CVBS support is desired. The exported mode table feeds mode enumeration, validation, and ENCI configuration in the C file.

## Dependencies

It includes `meson_drv.h` for `struct meson_drm` and `meson_venc.h` for `struct meson_cvbs_enci_mode`. Consumers also need DRM mode types through those includes.

## Integration Points

The declarations are part of the Meson display encoder registry. Other Meson display setup code can call the probe/remove functions and refer to the static CVBS modes without knowing bridge internals.

## Risks

Because the mode count is a macro tied to the array definition, adding CVBS standards requires updating both the macro and array. The `enci` pointer couples each public DRM mode to private VENC timing data; mismatches would produce a mode that validates but programs the wrong analog timing.

## Test/Build Signals

Compile-time signals are missing prototypes or incompatible `meson_cvbs_enci_mode` definitions. Runtime signals are the two advertised composite modes, successful encoder registration, and clean removal.
