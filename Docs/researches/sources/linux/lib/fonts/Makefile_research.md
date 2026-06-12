# Research: sources/linux/lib/fonts/Makefile

## Purpose

`fonts/Makefile` maps enabled font configuration symbols to the object files that make up the kernel font library.

## Important APIs and Data Structures

- `font-y` starts with `fonts.o` and optionally adds `font_rotate.o`.
- `font-$(CONFIG_FONT_*)` entries add individual built-in font objects.
- `obj-$(CONFIG_FONT_SUPPORT) += font.o` builds the composite font object when font support is enabled.

## Control Flow

Kbuild expands `font-y` based on configuration. Enabled font options append their matching `font_*.o` files, sorted by family and size. When `CONFIG_FONT_SUPPORT` is enabled, Kbuild links those members into `font.o`.

## Dependencies

The Makefile depends on `CONFIG_FONT_SUPPORT`, `CONFIG_FRAMEBUFFER_CONSOLE_ROTATION`, and all individual `CONFIG_FONT_*` symbols defined by Kconfig.

## Integration Points

It connects Kconfig font choices to the compiled font registry used by console, framebuffer, DRM panic, and related display code.

## Risks

A missing mapping between Kconfig and Makefile would produce a selectable font that is not built. Object ordering is intentional and documented as sorted by family/size; changing it can affect registry ordering if consumers depend on it.

## Test and Build Signals

Signals include `font.o` appearing only with `CONFIG_FONT_SUPPORT`, rotation support adding `font_rotate.o`, and each enabled `CONFIG_FONT_*` producing its corresponding object in the composite build.
