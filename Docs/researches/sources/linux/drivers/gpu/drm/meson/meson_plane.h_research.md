# Research: sources/linux/drivers/gpu/drm/meson/meson_plane.h

## Purpose

This header declares the primary OSD plane creation entry point for the Meson DRM driver.

## Important APIs/Data Structures

- `meson_plane_create(struct meson_drm *priv)` allocates and registers the primary DRM plane, including supported RGB formats and SoC-dependent AFBC modifiers.

The concrete primary-plane state structure is private to `meson_plane.c`.

## Control Flow

Core Meson DRM setup calls `meson_plane_create()` once the DRM device and Meson private state are initialized. The implementation creates a universal primary plane, attaches atomic helper callbacks, creates an immutable z-position property, and stores the result in `priv->primary_plane`.

## Dependencies

The header includes `meson_drv.h` for `struct meson_drm`. The implementation also depends on DRM plane APIs and AFBC helpers, but callers only need the creation function.

## Integration Points

The created primary plane is the OSD1 plane used by display pipelines and encoders. It integrates with AFBC decoder ops and shared VIU state through the Meson private object passed to this function.

## Risks

The header exposes only creation, so cleanup is handled by DRM/device-managed resources. Callers must initialize AFBC ops and canvas identifiers before plane updates require them.

## Test/Build Signals

Compile-time checks are limited to prototype visibility. Runtime signals include successful primary plane creation, z-position property creation, and advertised RGB/AFBC format modifiers matching the SoC.
