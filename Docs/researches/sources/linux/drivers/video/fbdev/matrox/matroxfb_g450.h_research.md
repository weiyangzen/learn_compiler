# Research: sources/linux/drivers/video/fbdev/matrox/matroxfb_g450.h

## Purpose

`matroxfb_g450.h` declares the G450/G550 alternate-output attachment API used by the Matrox framebuffer core. It also provides no-op stubs when G-series support is not compiled.

## Important APIs/Data Structures

The header exports `matroxfb_g450_connect(struct matrox_fb_info *minfo)` and `matroxfb_g450_shutdown(struct matrox_fb_info *minfo)` when `CONFIG_FB_MATROX_G` is enabled. It includes `matroxfb_base.h` for `struct matrox_fb_info`.

## Control Flow

There is no runtime control flow in the header beyond compile-time selection. Call sites can invoke the functions unconditionally; the preprocessor resolves them either to real external functions or empty inline stubs.

## Dependencies

The header depends on the Matrox base driver types and the Kconfig symbol `CONFIG_FB_MATROX_G`. It has no direct Linux subsystem dependencies beyond those inherited from `matroxfb_base.h`.

## Integration Points

This is the interface between the Matrox base initialization/removal path and `matroxfb_g450.c`. It lets the core driver register secondary and DVI outputs only when the matching hardware support object is present.

## Risks

The no-op fallback means builds without `CONFIG_FB_MATROX_G` silently omit G450 alternate outputs. Callers must still ensure `minfo` is valid when real support is compiled, because the header does not add validation.

## Test/Build Signals

Build signals are successful compilation in both enabled and disabled configurations. Runtime behavior is indirect: with support enabled, the base driver should see G450 output callbacks attached; with support disabled, calls should compile away with no output-side effects.
