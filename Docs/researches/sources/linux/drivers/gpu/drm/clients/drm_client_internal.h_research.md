# Research: sources/linux/drivers/gpu/drm/clients/drm_client_internal.h

## Purpose

This private header shares internal client setup hooks between the DRM client selection code and the optional client implementations. It lets `drm_client_setup.c` call fbdev and log setup without exposing those helpers as public DRM APIs.

## Important APIs/Data Structures

The header forward-declares `struct drm_device` and `struct drm_format_info`. It declares `drm_fbdev_client_setup()` when `CONFIG_DRM_FBDEV_EMULATION` is enabled and provides a zero-returning inline stub otherwise. It declares `drm_log_register()` when `CONFIG_DRM_CLIENT_LOG` is enabled and provides an empty inline stub otherwise.

## Control Flow

The control flow is preprocessor-driven. Compile-time feature flags choose either real function declarations or no-op stubs, allowing callers to be written against one internal interface while optional client code is omitted.

## Dependencies

The header depends on `CONFIG_DRM_FBDEV_EMULATION` and `CONFIG_DRM_CLIENT_LOG`. It avoids including heavy DRM headers by using forward declarations, leaving concrete type definitions to implementation files.

## Integration Points

`drm_client_setup.c` includes this header to dispatch to the selected client. `drm_fbdev_client.c` and `drm_log.c` provide the real implementations under their Kconfig guards.

## Risks

Stub behavior must match caller expectations: fbdev setup reports success when disabled, while log registration silently does nothing. If new optional clients are added, declarations and stubs need to stay synchronized with Makefile and Kconfig logic.

## Test/Build Signals

Builds should compile cleanly with either optional client disabled. Link failures would indicate that a real declaration was used without the corresponding object, while dead-code warnings or type errors would indicate the forward declarations no longer match implementation signatures.
