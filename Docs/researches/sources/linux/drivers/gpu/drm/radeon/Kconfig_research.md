# Research: sources/linux/drivers/gpu/drm/radeon/Kconfig

## Purpose
This Kconfig file defines build options for the legacy Radeon DRM driver and its optional userptr support.

## Important APIs/data structures
- `config DRM_RADEON` is a tristate `ATI Radeon` option.
- It depends on `DRM`, `PCI`, and either AGP availability or no AGP.
- It selects firmware loading, DRM client selection, DisplayPort/display helpers, KMS helper, suballocation, TTM, TTM helper, DRM exec, audio component integration, power, hwmon, backlight, interval tree, I2C, and ACPI helper options.
- `config DRM_RADEON_USERPTR` optionally forces MMU notifier support for userptr.

## Control flow
Kconfig dependency resolution controls visibility and selected helper subsystems. Enabling `DRM_RADEON_USERPTR` requires `DRM_RADEON` and selects `MMU_NOTIFIER`.

## Dependencies
The driver depends on PCI hardware support and a broad DRM/TTM/display helper stack. ACPI selections are conditional and include x86 WMI dependencies when needed.

## Integration points
The Radeon Makefile builds `radeon.o` under `CONFIG_DRM_RADEON`, and conditionally includes `radeon_mn.o` under `CONFIG_MMU_NOTIFIER`, matching the userptr option.

## Risks
The selected dependency surface is large, so configuration changes can affect audio, ACPI, power, display, memory management, and framebuffer emulation integration. Whitespace around some `select` lines is inconsistent but semantically harmless.

## Test/build signals
Build tests should cover built-in and module configurations, AGP and non-AGP configurations, ACPI and non-ACPI configurations, and `DRM_RADEON_USERPTR` with MMU notifier support selected.
