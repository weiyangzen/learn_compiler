# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/Makefile

## Purpose
This Makefile assembles the OMAP fbdev DSS module and its optional output components according to Kconfig selections. It defines the core `omapdss` composite object, compatibility-layer files, output-specific files, HDMI variants, and the debug compiler flag.

## Important APIs/Data Structures
- `obj-$(CONFIG_FB_OMAP2_DSS_INIT)` builds `omapdss-boot-init.o`.
- `obj-$(CONFIG_FB_OMAP2_DSS)` builds the composite `omapdss.o`.
- `omapdss-y` lists always-included core and compatibility objects: `core.o`, `dss.o`, feature code, DISPC code, display registration, output helpers, OF parsing, PLL helpers, manager/overlay/sysfs/apply compatibility, IRQ compatibility, and display sysfs.
- `omapdss-$(CONFIG_...)` conditionally appends DPI, VENC, SDI, DSI, HDMI common, HDMI4, and HDMI5 objects.
- `ccflags-$(CONFIG_FB_OMAP2_DSS_DEBUG) += -DDEBUG` enables debug logging at compile time.

## Control Flow
Kernel build logic first checks whether boot initialization and DSS are enabled. If DSS is enabled, kbuild composes `omapdss.o` from mandatory core files plus optional object fragments appended by output-specific config symbols. The result is built either built-in or as a module according to the main `FB_OMAP2_DSS` tristate value.

## Dependencies
- Consumes Kconfig symbols from the DSS Kconfig file.
- Relies on all listed source objects existing in the same directory.
- The composite object ordering matters for module linkage but runtime initialization is driven by the explicit init arrays in `core.c`, not Makefile order alone.

## Integration Points
- Ties `apply.c`, `dispc-compat.c`, and `display-sysfs.c` into the main `omapdss` object, making the legacy fbdev-compatible control surface available whenever DSS is built.
- Adds HDMI support in layers: common wrapper/PHY/PLL files plus OMAP4 or OMAP5 core files.
- Provides the `DEBUG` macro used by DSS logging helpers when `CONFIG_FB_OMAP2_DSS_DEBUG` is selected.

## Risks
- Any missing optional dependency in Kconfig can surface here as undefined symbols when an object is included without its prerequisites.
- The compatibility files are unconditional for `omapdss`, so fbdev/sysfs compatibility code is always part of this DSS build.
- HDMI common files are split from HDMI variant files; incorrect Kconfig selection could include common code without a usable variant or vice versa.

## Test and Build Signals
- Build matrix checks should include `FB_OMAP2_DSS=y` and `m`, each output option individually, all outputs together, and debug builds.
- `make drivers/video/fbdev/omap2/omapfb/dss/` or a broader kernel build should show `omapdss.o` linking with the expected object set.
- Debug builds should compile with `-DDEBUG` visible in verbose build output.
