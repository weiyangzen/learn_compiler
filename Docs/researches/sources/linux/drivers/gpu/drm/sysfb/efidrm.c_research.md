# Research: sources/linux/drivers/gpu/drm/sysfb/efidrm.c

## Purpose
This file implements a DRM/KMS driver for EFI-provided framebuffers exposed through sysfb platform devices.

## Important APIs/Data Structures
`struct efidrm_device` embeds `struct drm_sysfb_device` and owns one primary plane, CRTC, encoder, connector, and format list. `efidrm_get_format_si()` maps `screen_info` pixel masks to DRM formats. `efidrm_get_mem_flags()` selects an appropriate memory mapping mode from EFI memory attributes.

## Control Flow
Probe calls `efidrm_device_create()`. Creation validates that `screen_info_video_type()` is EFI, allocates the DRM device, extracts format/dimensions/resource/stride/visible size, optionally stores firmware EDID, acquires the framebuffer aperture, requests the memory region, maps it using WC/UC/WT/WB according to EFI attributes, initializes fixed-mode KMS objects, resets mode config, then returns for registration and client setup.

## Dependencies
It depends on EFI memory map support, sysfb platform data, screen_info helper functions, aperture helpers, DRM GEM shmem/fbdev helpers, EDID helpers, and shared sysfb modeset callbacks.

## Integration Points
The platform driver binds to `"efi-framebuffer"`. Kconfig selects `SYSFB` and `DRM_SYSFB_HELPER`. EDID from `sysfb_display_info` is attached when firmware provides a valid block.

## Risks
Wrong memory attribute selection can reduce performance or break access ordering. Visible size uses the resource returned from screen_info and must be consistent with stride and height. The driver intentionally exposes only the fixed firmware mode, not native display hardware capabilities.

## Test/Build Signals
Build requires EFI, DRM sysfb helper, and screen_info support. Runtime validation includes successful probe on UEFI systems, correct mapping path selection, fixed-mode display output, optional EDID property, and handoff when a native driver later claims the aperture.
