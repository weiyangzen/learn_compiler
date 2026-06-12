# Research: sources/linux/drivers/gpu/drm/meson/meson_encoder_dsi.h

## Purpose

This header declares the public Meson DSI encoder lifecycle functions used by the Meson DRM driver.

## Important APIs/Data Structures

- `meson_encoder_dsi_probe(struct meson_drm *priv)` creates the DSI encoder and bridge chain.
- `meson_encoder_dsi_remove(struct meson_drm *priv)` removes the DSI bridge if it was registered.

No data structures are exposed; the implementation keeps `struct meson_encoder_dsi` private to the C file.

## Control Flow

The header has no executable control flow. Driver initialization calls the probe function after core DRM/Meson state exists. Driver teardown calls remove to unregister the bridge.

## Dependencies

The prototypes require `struct meson_drm`, normally available from included Meson driver headers in consumers. The header itself does not include `meson_drv.h`, so including C files must already have the type declared or included.

## Integration Points

This is the narrow interface between core Meson DRM setup and the DSI encoder implementation. It hides OF graph discovery, bridge allocation, and ENCL programming details behind two functions.

## Risks

The header does not forward-declare `struct meson_drm`; consumers that include it without another Meson header may get compile failures. Because the private encoder state is opaque, all lifecycle correctness depends on the implementation storing and checking `priv->encoders[MESON_ENC_DSI]`.

## Test/Build Signals

Compile-time validation is sufficient for prototypes. Runtime signals are successful DSI bridge creation during probe and bridge removal during driver teardown.
