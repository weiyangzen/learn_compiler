# Research: sources/linux/drivers/gpu/drm/gud/Kconfig

## Purpose

This Kconfig file defines the `DRM_GUD` option for the Generic USB Display DRM driver. It controls whether the GUD USB display driver is built into the kernel, built as the `gud` module, or disabled.

## Important APIs/Data Structures

- `config DRM_GUD` is a tristate symbol named "GUD USB Display".
- Dependencies are `DRM`, `USB`, and `MMU`.
- Selected helper symbols are `LZ4_COMPRESS`, `DRM_CLIENT_SELECTION`, `DRM_KMS_HELPER`, `DRM_GEM_SHMEM_HELPER`, and `BACKLIGHT_CLASS_DEVICE`.
- The help text documents the driver as supporting GUD USB displays or display adapters and names the module `gud` when built as `M`.

## Control Flow

Kconfig has configuration-time flow rather than runtime flow. If prerequisites are met, the symbol can be enabled. Enabling it selects compression, DRM client, KMS, GEM shmem, and backlight support so the GUD source files can compile and expose their runtime features.

## Dependencies

The option depends on core DRM, USB, and MMU support. It selects LZ4 because `gud_pipe.c` can compress updates, DRM helper libraries because the driver uses atomic KMS and shmem GEM helpers, and backlight support because `gud_connector.c` can register connector backlights.

## Integration Points

- `sources/linux/drivers/gpu/drm/gud/Makefile` uses `CONFIG_DRM_GUD` to build `gud.o`.
- The enabled driver registers a USB driver from `gud_drv.c`.
- Selected DRM helpers support fbdev setup, atomic commits, damage tracking, GEM framebuffer creation, and connector helpers used by the implementation.

## Risks

- Because this option selects helper subsystems, disabling or changing selected symbols can break compile-time assumptions in the GUD source files.
- The MMU dependency matches use of vmalloc/shmem-style buffers; dropping it would need a memory-management audit.
- The help text is short and does not describe protocol limitations or supported USB IDs, so users may need runtime probing to confirm hardware support.

## Test/Build Signals

- Build signal: `CONFIG_DRM_GUD=m` produces `gud.ko`; `CONFIG_DRM_GUD=y` links the driver built in.
- Configuration signal: menuconfig only offers the option when DRM, USB, and MMU are enabled.
- Runtime signal: selecting the option allows matching USB interfaces to bind to the `gud` driver.
