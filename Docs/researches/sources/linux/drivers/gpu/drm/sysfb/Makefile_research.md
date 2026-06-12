# Research: sources/linux/drivers/gpu/drm/sysfb/Makefile

## Purpose
This Makefile maps sysfb Kconfig symbols to object files and composes the shared `drm_sysfb_helper` object from common helper sources.

## Important APIs/Data Structures
`drm_sysfb_helper-y` includes `drm_sysfb.o` and `drm_sysfb_modeset.o`; `drm_sysfb_helper-$(CONFIG_SCREEN_INFO)` conditionally adds `drm_sysfb_screen_info.o`. Object targets are attached to `CONFIG_DRM_SYSFB_HELPER`, `CONFIG_DRM_COREBOOTDRM`, `CONFIG_DRM_EFIDRM`, `CONFIG_DRM_OFDRM`, `CONFIG_DRM_SIMPLEDRM`, and `CONFIG_DRM_VESADRM`.

## Control Flow
The kernel build system expands these object lists based on enabled configuration symbols. Concrete drivers compile independently, while helper users depend on `drm_sysfb_helper.o` being selected by Kconfig.

## Dependencies
The Makefile depends on Kconfig symbol selections to avoid unresolved references. Screen-info parsing helpers are built only when `CONFIG_SCREEN_INFO` is enabled.

## Integration Points
This file is the build integration point for all C files in the sysfb directory. It lets concrete firmware framebuffer drivers share common modeset and parsing support without duplicating code.

## Risks
If a concrete driver can be built without selecting `DRM_SYSFB_HELPER`, link errors will result. If `drm_sysfb_screen_info.o` is omitted while a screen_info-based driver is built, prototypes guarded by `CONFIG_SCREEN_INFO` would not have definitions.

## Test/Build Signals
Build validation should cover each sysfb driver as built-in and module where allowed, plus configurations with and without `CONFIG_SCREEN_INFO`.
