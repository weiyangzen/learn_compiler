# Research: sources/linux/drivers/video/fbdev/omap/Makefile

## Purpose
This Makefile defines the Kbuild object composition for the OMAP1 framebuffer driver. It builds the base `omapfb` composite, forces the LCD DMA helper built-in when the base driver is enabled, and conditionally includes external controller and board/panel support objects.

## Important APIs/Data Structures
Key build variables are `obj-$(CONFIG_FB_OMAP)`, `obj-y`, `objs-yy`, `objs-y$(CONFIG_FB_OMAP_LCDC_EXTERNAL)`, `objs-y$(CONFIG_FB_OMAP_LCDC_HWA742)`, `lcds-y$(CONFIG_MACH_AMS_DELTA)`, `lcds-y$(CONFIG_MACH_OMAP_PALMTE)`, `lcds-y$(CONFIG_FB_OMAP_LCD_MIPID)`, and `omapfb-objs`. Core objects are `omapfb_main.o` and `lcdc.o`; optional objects include `sossi.o`, `hwa742.o`, `lcd_ams_delta.o`, `lcd_palmte.o`, and `lcd_mipid.o`.

## Control Flow
During Kbuild evaluation, enabling `CONFIG_FB_OMAP` adds `omapfb.o`. Inside the conditional block, `lcd_dma.o` is added to `obj-y` rather than the module object list, reflecting the comment that it must be built-in. Conditional object-variable concatenation then composes `omapfb-objs` and separately adds enabled LCD panel objects to `obj-$(CONFIG_FB_OMAP)`.

## Dependencies
The file depends on Kconfig symbols defined in the sibling `Kconfig` and machine symbols for supported boards. It also depends on Kbuild's composite object naming convention.

## Integration Points
The Makefile is the bridge between selected OMAP fbdev configuration and the actual source files compiled into or alongside the driver. It aligns with the Kconfig external LCDC, HWA742, MIPID, and board-specific options.

## Risks
The `lcd_dma.o` built-in rule can create linkage or availability surprises when `FB_OMAP` is a module, because the helper is intentionally not part of `omapfb-objs`. The variable naming pattern `objs-y$(CONFIG_...)` and `lcds-y$(CONFIG_...)` is compact but easy to misread; incorrect symbols would silently omit support files.

## Test/Build Signals
Useful build tests include `FB_OMAP=y`, `FB_OMAP=m`, and optional LCD/controller combinations. The expected signal is that `omapfb.o` always contains the core objects, optional controller objects appear only under matching config, and `lcd_dma.o` remains built-in whenever the base driver is enabled.
