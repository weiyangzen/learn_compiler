# Research: sources/linux/drivers/video/console/Kconfig

## Purpose
This Kconfig file defines build-time options for low-level console display drivers: VGA text console, MDA/Hercules console, SGI Newport console, dummy console, framebuffer console options, and HP STI console.

## Important APIs and Data Structures
This is declarative Kconfig rather than C code. Important symbols include `VGA_CONSOLE`, `MDA_CONSOLE`, `SGI_NEWPORT_CONSOLE`, `DUMMY_CONSOLE`, `DUMMY_CONSOLE_COLUMNS`, `DUMMY_CONSOLE_ROWS`, `FRAMEBUFFER_CONSOLE`, `FRAMEBUFFER_CONSOLE_LEGACY_ACCELERATION`, `FRAMEBUFFER_CONSOLE_DETECT_PRIMARY`, `FRAMEBUFFER_CONSOLE_ROTATION`, `FRAMEBUFFER_CONSOLE_DEFERRED_TAKEOVER`, and `STI_CONSOLE`.

## Control Flow
The file opens a `Console display driver support` menu. Each config stanza defines dependencies, defaults, selected helper symbols, and help text. `DUMMY_CONSOLE` is automatically enabled when VT, VGA console, or framebuffer console is enabled. Framebuffer console options layer additional behavior on top of `FRAMEBUFFER_CONSOLE`.

## Dependencies
Dependencies connect console support to architecture and subsystem symbols. Examples include VGA support on ALPHA/X86/selected ARM/MIPS systems, MDA depending on `VGA_CONSOLE && ISA`, Newport depending on `SGI_IP22 && HAS_IOMEM`, framebuffer console depending on `FB_CORE && !UML`, deferred takeover depending on built-in FB plus dummy console, and STI depending on `PARISC && HAS_IOMEM`.

## Integration Points
These symbols drive `drivers/video/console/Makefile` object selection and also select support libraries such as `FONT_SUPPORT`, `CRC32`, `VT_HW_CONSOLE_BINDING`, `STI_CORE`, and `APERTURE_HELPERS`.

## Risks
Misconfigured dependencies can either hide required consoles or build hardware-specific code on unsupported architectures. `FRAMEBUFFER_CONSOLE_LEGACY_ACCELERATION` defaults differ by architecture and can affect old fbdev drivers. Deferred takeover depends on built-in framebuffer support and dummy console, so modular or absent dependencies change boot display behavior.

## Test and Build Signals
Use `allyesconfig`, `allmodconfig`, and architecture-specific configs for x86, PARISC, SGI IP22, and ISA-capable targets to verify symbol visibility and object selection. Kconfig warning-free evaluation and expected Makefile object inclusion are the main build signals.
