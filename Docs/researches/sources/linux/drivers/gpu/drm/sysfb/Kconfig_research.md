# Research: sources/linux/drivers/gpu/drm/sysfb/Kconfig

## Purpose
This Kconfig file defines build-time options for DRM drivers that expose firmware-provided system framebuffers through DRM/KMS.

## Important APIs/Data Structures
Symbols include `DRM_SYSFB_HELPER`, `DRM_COREBOOTDRM`, `DRM_EFIDRM`, `DRM_OFDRM`, `DRM_SIMPLEDRM`, and `DRM_VESADRM`. The driver symbols select common DRM helpers such as aperture helpers, GEM shmem helpers, KMS helpers, client selection, and the shared sysfb helper.

## Control Flow
Kconfig has declarative dependency flow. Each concrete driver is enabled only when its platform dependencies are met, such as EFI for `DRM_EFIDRM`, OF and PPC for `DRM_OFDRM`, X86 for `DRM_VESADRM`, and MMU support for all concrete sysfb drivers.

## Dependencies
All options live under a menu depending on `DRM`. Some drivers depend on `SYSFB_SIMPLEFB` not being enabled unless `COMPILE_TEST` is used. EFI and VESA drivers select `SYSFB` because they consume system framebuffer platform devices.

## Integration Points
This file controls whether the source files in the sysfb directory are compiled. It also determines whether generic fbdev/client setup and aperture handoff functionality are available to the drivers.

## Risks
Dependency mistakes can create duplicate platform framebuffer ownership, especially around `SYSFB_SIMPLEFB`, EFI, and VESA. Missing helper selects would cause link failures because concrete drivers use shared DRM sysfb and GEM/KMS helper APIs.

## Test/Build Signals
Important build signals are allyesconfig/allmodconfig and COMPILE_TEST coverage across EFI, OF/PPC, X86, simpledrm, and coreboot configurations. Menu visibility should show the sysfb driver group only when DRM is enabled.
