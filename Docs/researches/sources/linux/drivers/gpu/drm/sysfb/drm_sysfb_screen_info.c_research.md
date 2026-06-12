# Research: sources/linux/drivers/gpu/drm/sysfb/drm_sysfb_screen_info.c

## Purpose
This file converts Linux `screen_info` firmware framebuffer data into validated DRM sysfb dimensions, memory resources, stride, and visible size.

## Important APIs/Data Structures
Exported functions are `drm_sysfb_get_width_si()`, `drm_sysfb_get_height_si()`, `drm_sysfb_get_memory_si()`, `drm_sysfb_get_stride_si()`, and `drm_sysfb_get_visible_size_si()`. A local helper validates nonzero `u64` sizes against a maximum and `S64_MAX`.

## Control Flow
Width and height read `lfb_width` and `lfb_height` through shared nonzero integer validation. Memory lookup calls `screen_info_resources()` and returns the first resource or NULL with a warning. Stride uses `lfb_linelength` or the DRM minimum pitch when firmware reports zero, then validates it against resource size divided by height. Visible size is `PAGE_ALIGN(height * stride)` and must fit within the full resource.

## Dependencies
It depends on `linux/screen_info.h`, DRM format helpers, DRM logging, and shared `drm_sysfb_helper` validation functions.

## Integration Points
EFI and VESA DRM drivers use these helpers during probe to interpret `sysfb_display_info`. The functions are built only when `CONFIG_SCREEN_INFO` is enabled.

## Risks
The visible size multiplication uses `height * stride` before validation; callers rely on validated bounded inputs. If firmware reports unusual stride or resource sizes, probe may fail even if the buffer could be partially usable.

## Test/Build Signals
Build coverage requires `CONFIG_SCREEN_INFO`. Runtime signals include warnings for zero dimensions, absent memory resource, invalid stride, or visible size exceeding the firmware memory resource.
