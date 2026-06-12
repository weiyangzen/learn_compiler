# Research: sources/linux/drivers/gpu/drm/gma500/Kconfig

## Purpose
This Kconfig entry exposes the Intel GMA500/GMA600/GMA3600/GMA3650 KMS framebuffer DRM driver as `DRM_GMA500`.

## Important APIs/Data Structures
The important symbol is `config DRM_GMA500`, a tristate option named "Intel GMA500/600/3600/3650 KMS Framebuffer". It selects DRM client selection, KMS helper support, I2C helpers, ACPI video/backlight/input/platform/WMI dependencies when ACPI is enabled, and fbdev IOMEM helpers when DRM fbdev emulation is enabled.

## Control Flow
Kconfig has no runtime control flow. At configuration time it limits the driver to `DRM && PCI && X86 && HAS_IOPORT`, then selects support libraries required by the build.

## Dependencies
Hard dependencies are DRM, PCI, X86, and I/O port access. Optional selections cover fbdev emulation and ACPI-native backlight/video integration.

## Integration Points
The symbol controls compilation of `gma500_gfx.o` in the Makefile. Its selected options explain why the driver can use DRM KMS helpers, I2C bit-banging, ACPI backlight policy, and fbdev helper code without separate user selections.

## Risks
The help text labels the driver experimental. Broad `select` usage can force ACPI and backlight support into builds when ACPI is enabled. The option is X86-only and not suitable for generic PCI display experiments.

## Test/Build Signals
Build signals are successful `CONFIG_DRM_GMA500=m` and `=y` builds with and without `CONFIG_DRM_FBDEV_EMULATION` and `CONFIG_ACPI`. Runtime signals depend on matching PCI IDs in files outside this work item.
