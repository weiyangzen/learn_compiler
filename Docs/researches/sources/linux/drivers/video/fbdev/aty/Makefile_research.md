# Research: sources/linux/drivers/video/fbdev/aty/Makefile

## Purpose

This Makefile defines Kbuild objects for ATI framebuffer drivers under `drivers/video/fbdev/aty`. It selects Mach64 `atyfb`, Rage128 `aty128fb`, and Radeon `radeonfb` objects based on framebuffer configuration symbols.

## Important APIs and Data Structures

- `obj-$(CONFIG_FB_ATY) += atyfb.o` builds the Mach64 driver aggregate.
- `obj-$(CONFIG_FB_ATY128) += aty128fb.o` builds the Rage128 driver from `aty128fb.c`.
- `obj-$(CONFIG_FB_RADEON) += radeonfb.o` builds the Radeon aggregate.
- `atyfb-y`, `atyfb-$(CONFIG_FB_ATY_GX)`, and `atyfb-$(CONFIG_FB_ATY_CT)` define conditional Mach64 object composition.
- `radeonfb-y`, `radeonfb-$(CONFIG_FB_RADEON_I2C)`, and `radeonfb-$(CONFIG_FB_RADEON_BACKLIGHT)` define conditional Radeon object composition.

## Control Flow

There is no runtime control flow. Kbuild evaluates config symbols and constructs composite object lists. For Mach64 and Radeon, the `*-objs := $(*-y)` aliases expose the selected object list to Kbuild. Rage128 is a single object and does not need an aggregate list.

## Dependencies

The file depends on Kbuild variable semantics and the named C/object files existing in the same directory. Its behavior is driven by Kconfig symbols `CONFIG_FB_ATY`, `CONFIG_FB_ATY128`, `CONFIG_FB_RADEON`, `CONFIG_FB_ATY_GX`, `CONFIG_FB_ATY_CT`, `CONFIG_FB_RADEON_I2C`, and `CONFIG_FB_RADEON_BACKLIGHT`.

## Integration Points

- Controls whether `aty128fb.c` participates in the build for `CONFIG_FB_ATY128`.
- Connects `atyfb.h` users to the Mach64 object set, although this file itself does not include headers.
- Coordinates optional Radeon I2C/backlight components with the base Radeon framebuffer object.

## Risks

- Object-list drift can cause unresolved symbols if source files are renamed or optional objects are omitted for a config that references their symbols.
- The Makefile does not express source-level dependencies; header and symbol correctness are left to the compiler/linker.
- Single-object `aty128fb.o` means all Rage128 optional code is controlled inside the C file rather than split at Kbuild level.

## Test and Build Signals

- Build `CONFIG_FB_ATY`, `CONFIG_FB_ATY128`, and `CONFIG_FB_RADEON` combinations to verify Kbuild object selection.
- Link failures involving Mach64 optional symbols, Radeon I2C/backlight, or `aty128fb` registration are the main signals that this file or adjacent object lists are inconsistent.
