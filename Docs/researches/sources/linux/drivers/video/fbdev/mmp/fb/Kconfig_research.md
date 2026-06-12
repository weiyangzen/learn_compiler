# Research: sources/linux/drivers/video/fbdev/mmp/fb/Kconfig

## Purpose

`mmp/fb/Kconfig` defines the framebuffer buffer-driver option for the Marvell MMP Display Subsystem.

## Important APIs/Data Structures

The symbol is `MMP_FB`, a tristate option for the Marvell MMP fb driver. It depends on `FB`, selects `FB_IOMEM_HELPERS`, and defaults to `y` when the parent menu is enabled.

## Control Flow

There is no runtime flow. Kconfig determines whether `mmpfb.o` is built and ensures I/O memory fb helper support is selected.

## Dependencies

The option depends on the Linux fbdev subsystem. It is normally reached through the parent `MMP_DISP` menu.

## Integration Points

This symbol controls building `mmp/fb/mmpfb.c`, the user-visible fbdev frontend that consumes paths registered by the MMP hardware controller.

## Risks

The default `y` can build the framebuffer frontend even if no matching platform data registers an `mmp-fb` device. Runtime probe still fails without path and overlay platform data.

## Test/Build Signals

Build signals include `CONFIG_MMP_FB` selecting `FB_IOMEM_HELPERS` and producing `mmpfb.o`. Runtime signals are framebuffer probe and `/dev/fb*` registration when platform data is present.
