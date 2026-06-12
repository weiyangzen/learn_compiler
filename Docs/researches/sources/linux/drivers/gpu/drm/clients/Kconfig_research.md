# Research: sources/linux/drivers/gpu/drm/clients/Kconfig

## Purpose

This Kconfig fragment defines the in-kernel DRM client library and the selectable built-in clients that can take over a DRM modesetting device before userspace is ready. It controls fbdev emulation, the boot log client, fbdev buffer overallocation, legacy physical-smem leakage, and the default client choice.

## Important APIs/Data Structures

Key symbols are `DRM_CLIENT_LIB`, `DRM_CLIENT_SELECTION`, `DRM_CLIENT_SETUP`, `DRM_FBDEV_EMULATION`, `DRM_FBDEV_OVERALLOC`, `DRM_FBDEV_LEAK_PHYS_SMEM`, `DRM_CLIENT_LOG`, `DRM_CLIENT_DEFAULT_FBDEV`, `DRM_CLIENT_DEFAULT_LOG`, and the string symbol `DRM_CLIENT_DEFAULT`.

`DRM_FBDEV_EMULATION` and `DRM_CLIENT_LOG` both select `DRM_CLIENT` and `DRM_CLIENT_SETUP`. `DRM_CLIENT_LIB` selects `DRM_KMS_HELPER` and `FB_CORE` when fbdev emulation is enabled, while `DRM_CLIENT_LOG` also selects drawing and font support.

## Control Flow

Configuration starts with hidden library and selection symbols, then opens a "Supported DRM clients" menu gated by `DRM_CLIENT_SELECTION`. User-visible client symbols feed a default-client choice. The selected choice becomes the compile-time string value of `CONFIG_DRM_CLIENT_DEFAULT`, later used by the runtime setup code.

## Dependencies

All symbols depend directly or indirectly on `DRM`. fbdev support depends on framebuffer-console related symbols for primary-console detection, while log support depends on `DRM_DRAW` and `FONT_SUPPORT`. The dangerous physical-smem leak option is gated by `DRM_FBDEV_EMULATION && EXPERT`.

## Integration Points

Drivers that support in-kernel clients select `DRM_CLIENT_SELECTION`; drivers that want default client setup select or rely on `DRM_CLIENT_SETUP`. The values here drive `clients/Makefile` object inclusion and `drm_client_setup.c` runtime selection through `CONFIG_DRM_CLIENT_DEFAULT`.

## Risks

Kconfig `select` chains can pull in helper code unexpectedly or miss required helper dependencies if changed carelessly. `DRM_FBDEV_LEAK_PHYS_SMEM` intentionally preserves legacy unsafe behavior and should remain expert-only. The default-client choice must stay synchronized with runtime accepted names such as `fbdev` and `log`.

## Test/Build Signals

Build signals are object inclusion for `drm_client_lib.o`, `drm_fbdev_client.o`, and `drm_log.o` under matching configs. Menuconfig should expose only supported client choices, and kernel command line override `drm_client_lib.active=...` should correspond to the configured defaults.
