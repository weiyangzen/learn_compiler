# Research: sources/linux/drivers/video/fbdev/sbuslib.h

## Purpose
`sbuslib.h` declares the shared SBUS framebuffer helper interface and convenience macros for fb_ops initialization. It lets individual SBUS framebuffer drivers reuse common variable initialization, mmap handling, legacy ioctl handling, default IO, and cfb drawing callbacks.

## Important APIs and Data Structures
- `struct sbus_mmap_map` describes one logical mmap segment with virtual offset, physical offset, and size.
- `SBUS_MMAP_FBSIZE(n)` expresses map sizes as multiples of framebuffer size, and `SBUS_MMAP_EMPTY` marks empty mappings.
- Function declarations expose `sbusfb_fill_var()`, `sbusfb_mmap_helper()`, `sbusfb_ioctl_helper()`, and `sbusfb_compat_ioctl()`.
- `__FB_DEFAULT_SBUS_OPS_RDWR`, `__FB_DEFAULT_SBUS_OPS_DRAW`, `__FB_DEFAULT_SBUS_OPS_IOCTL`, and `__FB_DEFAULT_SBUS_OPS_MMAP` compose common `fb_ops` members.
- `FB_DEFAULT_SBUS_OPS(prefix)` expands all common SBUS operations, expecting driver-specific `<prefix>_sbusfb_ioctl` and `<prefix>_sbusfb_mmap` functions.

## Control Flow
- The header has no runtime control flow.
- Its macros affect compile-time construction of framebuffer operation tables in SBUS drivers.
- The compat macro conditionally includes `.fb_compat_ioctl = sbusfb_compat_ioctl` when `CONFIG_COMPAT` is enabled.

## Dependencies
- Forward-declares kernel structures to keep the header lightweight.
- Depends on fbdev helper symbols such as `fb_io_read`, `fb_io_write`, `cfb_fillrect`, `cfb_copyarea`, and `cfb_imageblit` being visible at macro expansion sites through included fb headers.
- Function implementations live in `sbuslib.c`.

## Integration Points
- Used by SBUS framebuffer drivers to avoid duplicating boilerplate fb_ops members and helper declarations.
- Encodes a naming convention for per-driver ioctl/mmap wrappers through the `prefix` macro parameter.
- Provides the table format consumed by `sbusfb_mmap_helper()`.

## Risks
- Macro expansion depends on drivers defining correctly named wrapper functions; mismatches produce compile/link errors.
- `SBUS_MMAP_FBSIZE(n)` returns a negative value, so callers must use signed-compatible constants even though `size` is unsigned in `struct sbus_mmap_map`; this relies on the implementation interpreting the stored value as signed.
- The default ops choose cfb software drawing and fb I/O read/write, which may be inappropriate for drivers needing custom synchronization.

## Test and Build Signals
- Build validation occurs through SBUS framebuffer drivers that include the macro in their `fb_ops`.
- Compat and non-compat builds should both compile to confirm ioctl macro selection.
- Runtime confidence is indirect through successful mmap, read/write, draw, and legacy ioctl behavior in consuming SBUS drivers.
