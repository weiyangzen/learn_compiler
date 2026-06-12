# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-osd.h

## Purpose
`vivid-osd.h` declares the optional vivid framebuffer/OSD helpers and provides no-op fallbacks when OSD support is disabled.

## Important APIs/Data Structures
When `CONFIG_VIDEO_VIVID_OSD` is enabled, it declares `vivid_fb_init()`, `vivid_fb_deinit()`, `vivid_fb_clear()`, and `vivid_fb_green_bits()`. Otherwise, inline fallbacks return `-ENODEV`, do nothing, or report five green bits.

## Control Flow
Callers can invoke the helpers without local `#ifdef` blocks. The compile-time configuration chooses whether real framebuffer registration and clearing occur.

## Dependencies
It assumes `struct vivid_dev` and `ENODEV` are visible from includers or broader kernel includes.

## Integration Points
Included by controls and capture/output code that interacts with overlay state. The fallback lets those files compile without framebuffer support.

## Risks
The fallback `vivid_fb_green_bits()` returning 5 may influence code paths that assume RGB555 behavior when OSD is disabled. Missing type/error includes make it include-order dependent.

## Test/Build Signals
Build should pass with `CONFIG_VIDEO_VIVID_OSD` both enabled and disabled. Runtime signals are framebuffer registration only in enabled builds and harmless no-op behavior otherwise.
