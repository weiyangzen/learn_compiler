# Research: sources/linux/lib/fonts/Kconfig

## Purpose

`fonts/Kconfig` defines kernel configuration options for compiled-in console and panic/debug display fonts.

## Important APIs and Data Structures

This is Kconfig metadata rather than C code. It defines `FONT_SUPPORT`, the `FONTS` selection menu, individual `FONT_*` booleans for built-in bitmap fonts, and `FONT_AUTOSELECT` fallback behavior.

## Control Flow

When `FONT_SUPPORT` is enabled, `FONTS` optionally exposes font choices to users depending on framebuffer console, STI console, DRM panic, or DRM client log support. Individual font entries apply architecture and console dependencies, defaults for common platforms, and help text. `FONT_AUTOSELECT` becomes true only when none of the explicit font choices are enabled, and selects `FONT_8x16`.

## Dependencies

Options depend on console/display symbols such as `FRAMEBUFFER_CONSOLE`, `STI_CONSOLE`, `DRM_PANIC`, `DRM_CLIENT_LOG`, `BOOTX_TEXT`, and `EARLYFB`, plus architecture symbols including `SPARC`, `MAC`, `AMIGA`, `ARM`, and `ARCH_ACORN`.

## Integration Points

The selected `CONFIG_FONT_*` symbols feed `fonts/Makefile`, which decides which font object files are built into `font.o`. Console and panic display code rely on at least one usable font being available.

## Risks

Dependency expressions determine whether users can see or select fonts, so changes can affect platform defaults. `FONT_AUTOSELECT` can silently enable `FONT_8x16` when no explicit font is chosen. Some help text notes that specific fonts are not supported by all drivers.

## Test and Build Signals

Signals include Kconfig resolution for representative framebuffer, DRM panic, SPARC, Mac, Amiga, and Acorn configurations; expected autoselection of `FONT_8x16`; and Makefile output containing only objects for enabled font symbols.
