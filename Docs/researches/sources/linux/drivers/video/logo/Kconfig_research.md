# Research: sources/linux/drivers/video/logo/Kconfig

## Purpose
This Kconfig file defines the boot logo configuration menu and source-image path options for Linux framebuffer logos. It lets builds select mono, VGA16, and CLUT224 logo variants and override the input PNM files.

## Important APIs/Data Structures
The main symbols are `LOGO`, `FB_LOGO_EXTRA`, `LOGO_LINUX_MONO`, `LOGO_LINUX_MONO_FILE`, `LOGO_LINUX_VGA16`, `LOGO_LINUX_VGA16_FILE`, `LOGO_LINUX_CLUT224`, and `LOGO_LINUX_CLUT224_FILE`. Defaults select architecture-specific logo files for several platforms and the generic Linux logo otherwise.

## Control Flow
Kconfig control flow is declarative. `menuconfig LOGO` depends on `FB_CORE || SGI_NEWPORT_CONSOLE`; child symbols are visible only inside `if LOGO`. File path string symbols depend on their corresponding logo type. `LOGO_LINUX_CLUT224` defaults to enabled.

## Dependencies
The file depends on Kconfig symbols for framebuffer core, SGI console support, framebuffer built-in state, SPU base, and several architecture/platform symbols used in default file selection.

## Integration Points
The selected symbols feed `drivers/video/logo/Makefile`, which builds generated C logo objects from the chosen PNM files using `pnmtologo`. `logo.c` uses the resulting `CONFIG_LOGO_LINUX_*` symbols to select a runtime logo for a requested depth.

## Risks
The string file options trust paths to valid ASCII PNM files; invalid paths or binary PNM content fail later during host-tool generation. `LOGO_LINUX_CLUT224` defaults on when `LOGO` is enabled, increasing generated-object coverage unless explicitly disabled.

## Test/Build Signals
Build validation is `olddefconfig`/Kconfig parsing plus compilation with each logo type enabled. Functional signals are successful generation of `logo_linux_mono.c`, `logo_linux_vga16.c`, and `logo_linux_clut224.c` from the configured file paths.
