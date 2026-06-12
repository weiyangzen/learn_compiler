# Research: sources/linux/drivers/gpu/drm/meson/meson_encoder_cvbs.c

## Purpose

This file implements the Meson DRM CVBS encoder bridge. It exposes fixed PAL and NTSC composite modes, attaches to an external connector bridge from the device tree, programs ENCI composite timings, configures the 27 MHz CVBS clock path, and enables/disables the VDAC.

## Important APIs/Data Structures

- `struct meson_encoder_cvbs` contains a DRM encoder, DRM bridge, and Meson private pointer.
- `meson_cvbs_modes` is the exported table of two supported modes: PAL `720x576i` and NTSC `720x480i`, each linked to an ENCI timing structure from `meson_venc.h`.
- `meson_cvbs_get_mode()` matches an incoming DRM mode to the fixed supported set.
- `meson_encoder_cvbs_bridge_funcs` supplies attach, mode validation, mode enumeration, atomic check, enable, and disable callbacks.
- Public entry points are `meson_encoder_cvbs_probe()` and `meson_encoder_cvbs_remove()`.

## Control Flow

Probe allocates a bridge-backed encoder, resolves OF graph port 0 endpoint 0 for the CVBS connector, adds the Meson bridge, creates a simple TVDAC encoder, attaches the bridge without creating a connector directly, creates a `drm_bridge_connector`, attaches it to the encoder, and stores the object in `priv->encoders[MESON_ENC_CVBS]`. During mode enumeration, both static modes are duplicated into the connector. Atomic check rejects any adjusted CRTC mode outside the static set. Atomic enable retrieves the connector and CRTC state, maps the adjusted mode to an ENCI mode, calls `meson_venci_cvbs_mode_set`, configures VCLK2 for 27 MHz through `meson_vclk_setup`, clears ATV DAC source selection, and writes SoC-specific VDAC enable values. Disable turns the VDAC off with G12A-specific register offsets when needed.

## Dependencies

The file uses DRM bridge, bridge connector, EDID/mode helpers, simple KMS encoder helpers, OF graph, Meson register definitions, `meson_vclk.h`, and `meson_encoder_cvbs.h`.

## Integration Points

CVBS is one output encoder in `priv->encoders`. It depends on Meson VENC ENCI programming and the VCLK helper for composite timing. The downstream connector bridge is discovered from the DRM device node, making device-tree graph correctness essential.

## Risks

The mode set is intentionally limited to two interlaced composite modes. VDAC values are SoC-specific magic constants; incorrect compatible detection can leave analog output disabled or misbiased. If the remote connector bridge is absent, probe returns success with CVBS unavailable, so missing hardware can be silent except for the info message.

## Test/Build Signals

Build signals require DRM bridge connector and Meson VENC/VCLK symbols. Runtime validation should test PAL and NTSC mode enumeration, rejection of other modes, analog output on GXBB/GXL/GXM/G12A, bridge connector creation, and VDAC disable on connector shutdown.
