# Research: sources/linux/drivers/gpu/drm/meson/meson_encoder_hdmi.h

## Purpose

This header declares the public Meson HDMI encoder lifecycle functions used by the Meson DRM driver.

## Important APIs/Data Structures

- `meson_encoder_hdmi_probe(struct meson_drm *priv)` creates the HDMI encoder, Meson bridge, bridge connector, and CEC notifier path.
- `meson_encoder_hdmi_remove(struct meson_drm *priv)` removes the HDMI bridge if present.

The HDMI encoder structure remains private to `meson_encoder_hdmi.c`.

## Control Flow

The header has no runtime logic. Core Meson DRM setup invokes probe during display initialization and remove during teardown. The implementation then manages all DRM bridge callbacks internally.

## Dependencies

The prototypes reference `struct meson_drm`; consumers must include or forward-declare the Meson DRM type before using this header. No DRM or Linux headers are included here.

## Integration Points

This is the public entry point for registering the HDMI output path. It decouples core driver setup from the details of OF graph bridge lookup, VENC/VCLK programming, connector property creation, and CEC notifier registration.

## Risks

The minimal header surface means compile correctness depends on include order for `struct meson_drm`. Runtime lifecycle assumptions are hidden in the C file, especially storage in `priv->encoders[MESON_ENC_HDMI]`.

## Test/Build Signals

Build signals are prototype visibility and type declaration correctness. Runtime signals are successful HDMI encoder setup, registered connector properties, and clean bridge removal.
