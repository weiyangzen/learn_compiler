# Research: sources/linux/include/linux/linux_logo.h

## Purpose
`linux_logo.h` declares framebuffer boot logo types, built-in logo objects, and helper functions for selecting or appending logos.

## Important APIs/Data Structures
Logo type constants identify monochrome, VGA16, 224-color CLUT, and 256-level grayscale formats. `struct linux_logo` stores type, width, height, CLUT size, CLUT pointer, and pixel data pointer. External logos include `logo_linux_mono`, `logo_linux_vga16`, `logo_linux_clut224`, and `logo_spe_clut224`. `fb_find_logo(int depth)` selects an appropriate logo for framebuffer depth. `fb_append_extra_logo()` is available only with `CONFIG_FB_LOGO_EXTRA`.

## Control Flow
Framebuffer boot code calls `fb_find_logo()` with display depth and receives a matching built-in logo. Optional extra-logo support appends additional logos; without that config, the append helper is an inline no-op.

## Dependencies
It includes `linux/init.h` and relies on framebuffer logo data generated or compiled elsewhere.

## Integration Points
Framebuffer console and boot display code include this header to show Linux logos during early display initialization. Architecture/platform-specific extra logos can integrate through `fb_append_extra_logo()`.

## Risks
Logo data pointers must match the declared type, dimensions, and CLUT size. Extra-logo support is config-dependent, so callers cannot rely on side effects when disabled. Built-in logo availability depends on framebuffer logo configuration.

## Test/Build Signals
Build with framebuffer logo support and optional extra-logo support. Runtime signals include correct logo selection at different depths, valid CLUT rendering, and no-op behavior when extra logo support is disabled.
