# Research: sources/linux/drivers/gpu/drm/xe/xe_defaults.h

## Purpose
`xe_defaults.h` centralizes default Xe driver settings used by module parameters and configfs fallbacks.

## Important APIs/Data Structures
The file defines defaults for GuC log level, display probing, VRAM BAR size, force-probe string, SR-IOV VF management, admin-only PF mode, wedged mode, wedged-mode string, and SVM notifier size.

## Control Flow
There is no runtime control flow. Preprocessor values are selected at build time, notably debug GuC log level via `CONFIG_DRM_XE_DEBUG` and display probing via `CONFIG_DRM_XE_DISPLAY`.

## Dependencies
The header includes `xe_device_types.h` because wedged mode constants are device-type definitions. It also depends on Kconfig symbols for debug and display defaults.

## Integration Points
`xe_configfs.c` uses SR-IOV/admin defaults. `xe_device.c` uses wedged-mode defaults during early probe. Module parameter code can share these values as canonical defaults.

## Risks
Defaults are user-visible policy. Changing them can alter probe behavior, logging volume, virtualization behavior, recovery mode, or display enablement across all devices.

## Test/Build Signals
Build-time Kconfig combinations are the main signal. Runtime smoke tests should verify defaults in module params, configfs fallback reads, and wedged-mode initialization.
