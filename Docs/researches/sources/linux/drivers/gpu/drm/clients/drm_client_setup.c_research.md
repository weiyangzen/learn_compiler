# Research: sources/linux/drivers/gpu/drm/clients/drm_client_setup.c

## Purpose

This file implements the exported entry points that DRM drivers call to start in-kernel DRM clients after device registration. It chooses between fbdev emulation and the boot log client based on the configured default and the `drm_client_lib.active` module parameter.

## Important APIs/Data Structures

Public exported functions are `drm_client_setup()`, `drm_client_setup_with_fourcc()`, and `drm_client_setup_with_color_mode()`. The module parameter `active` is backed by the static `drm_client_default` buffer initialized from `CONFIG_DRM_CLIENT_DEFAULT`.

The file uses `struct drm_device`, `struct drm_format_info`, `drm_core_check_feature()`, `DRIVER_MODESET`, `drm_format_info()`, and `drm_driver_color_mode_format()`.

## Control Flow

`drm_client_setup()` first rejects devices without `DRIVER_MODESET`. If the active client string is `fbdev` and fbdev emulation is compiled in, it calls `drm_fbdev_client_setup()` and warns on failure. If the active string is `log` and the log client is compiled in, it calls `drm_log_register()`. Any other non-empty string produces an unknown-client warning.

The two compatibility wrappers convert either a DRM fourcc or a legacy color mode into a `struct drm_format_info` before delegating to `drm_client_setup()`.

## Dependencies

The file depends on DRM core device/driver helpers, DRM FourCC format lookup, and internal client hooks from `drm_client_internal.h`. Its active branches depend at compile time on `CONFIG_DRM_FBDEV_EMULATION` and `CONFIG_DRM_CLIENT_LOG`.

## Integration Points

DRM drivers call these functions after `drm_dev_register()`. The selected clients are later managed by DRM client infrastructure and destroyed during `drm_dev_unregister()`. Runtime policy comes from Kconfig defaults and the `drm_client_lib.active` kernel/module parameter.

## Risks

Calling setup before device registration is warned about by the fbdev path, and calling it on non-modeset drivers is ignored. Unknown active-client strings disable expected early display behavior. The color-mode wrapper is documented as legacy and can preserve older driver assumptions that do not map cleanly to modern format handling.

## Test/Build Signals

Build signals include exported symbols resolving for drivers that call them. Runtime signals are DRM debug messages for non-modeset devices, warnings for failed fbdev setup, and warnings for unknown client names. Boot tests should verify that `drm_client_lib.active=fbdev` and `drm_client_lib.active=log` select the intended client when compiled.
