# Research: sources/linux/arch/mips/lantiq/Makefile

## Purpose
- Describes the base object layout for the Lantiq MIPS platform layer and conditionally includes SoC-specific subdirectories.

## Important APIs/Data Structures
- `obj-y := irq.o clk.o prom.o` defines the always-built core.
- `obj-$(CONFIG_EARLY_PRINTK)` adds `early_printk.o`, and SoC-specific config symbols gate the `xway/` and `falcon/` directories.

## Control Flow
- Kbuild always compiles the shared interrupt, clock, and PROM support objects.
- It conditionally folds in early console support and then descends into the XWAY or Falcon subtrees depending on Kconfig.

## Dependencies
- Depends directly on `CONFIG_EARLY_PRINTK`, `CONFIG_SOC_TYPE_XWAY`, and `CONFIG_SOC_FALCON` from the Lantiq Kconfig file.
- Assumes the corresponding source files and subdirectory Makefiles exist and remain consistent with the selected SoC family.

## Integration Points
- This file is the build bridge between architecture Kconfig choices and the concrete Lantiq implementation units that the kernel links.
- A change here immediately affects which init paths, clock providers, and reset code become part of the image.

## Risks
- Build-policy mistakes here silently omit required platform objects or link the wrong SoC subtree, which will surface as early boot failure rather than a clean compile error.

## Test/Build Signals
- The resulting object list is the main build signal.
- Successful boot with working IRQ, PROM, and SoC-specific init paths is the runtime confirmation that the selection is correct.
