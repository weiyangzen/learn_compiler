# Research: sources/linux/include/drm/clients/drm_client_setup.h

## Purpose
This header declares helpers for setting up generic DRM clients, with optional format selection by `drm_format_info`, FourCC, or color mode. When client setup is disabled in Kconfig, it provides no-op inline stubs.

## Important APIs/data structures
- `drm_client_setup(struct drm_device *dev, const struct drm_format_info *format)` configures client setup for an explicit format descriptor.
- `drm_client_setup_with_fourcc(struct drm_device *dev, u32 fourcc)` selects by pixel FourCC.
- `drm_client_setup_with_color_mode(struct drm_device *dev, unsigned int color_mode)` selects by color mode.
- The header forward declares `struct drm_device` and `struct drm_format_info`.

## Control flow
Callers invoke one setup helper after DRM device initialization. If `CONFIG_DRM_CLIENT_SETUP` is enabled, the linked implementation performs setup. Otherwise, the inline stubs return immediately and client setup becomes a compile-time no-op.

## Dependencies
It includes `<linux/types.h>` for `u32` and uses DRM device/format types by forward declaration. Behavior depends on the `CONFIG_DRM_CLIENT_SETUP` build option.

## Integration points
DRM drivers can call this header from probe/init paths to create standard client-facing services such as fbdev-style clients. Pixel-format choices integrate with DRM format metadata and color-mode policy.

## Risks
Because disabled builds compile to no-ops, callers must not rely on side effects unconditionally. Passing unsupported FourCC or color-mode values must be handled by the implementation. The API does not return status, so setup failures may be reported through logs or later missing clients.

## Test/build signals
Build signals are successful compilation under both enabled and disabled Kconfig paths. Runtime signals include expected DRM client creation when enabled and absence of unresolved references/no behavior change when disabled.
