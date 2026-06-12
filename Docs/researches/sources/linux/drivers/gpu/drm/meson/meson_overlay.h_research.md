# Research: sources/linux/drivers/gpu/drm/meson/meson_overlay.h

## Purpose

This header declares the creation entry point for the Meson VD overlay plane.

## Important APIs/Data Structures

- `meson_overlay_create(struct meson_drm *priv)` allocates and registers the overlay DRM plane and stores it in Meson private state.

The concrete `struct meson_overlay` is private to `meson_overlay.c`.

## Control Flow

Core Meson DRM setup calls `meson_overlay_create()` after a `drm_device` and `meson_drm` private state are ready. The implementation registers the plane with supported formats/modifiers and atomic helper callbacks.

## Dependencies

The header includes `meson_drv.h`, which supplies `struct meson_drm` and shared driver state. The implementation depends on DRM plane APIs, but those details are not exposed here.

## Integration Points

This function is the public boundary between display-device initialization and the overlay-plane implementation. The created plane becomes `priv->overlay_plane` and participates in atomic commits with the primary plane and encoders.

## Risks

The header exposes no destroy function; cleanup relies on DRM/device-managed allocation and plane cleanup callbacks in the implementation. Callers must ensure the Meson DRM state has valid canvas IDs and DRM device pointers before creating the plane.

## Test/Build Signals

Compile-time validation is the function prototype and `struct meson_drm` visibility. Runtime signals include successful plane registration and advertised YUV/Amlogic FBC format support.
