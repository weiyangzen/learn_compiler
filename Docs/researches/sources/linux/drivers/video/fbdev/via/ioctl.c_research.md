# Research: sources/linux/drivers/video/fbdev/via/ioctl.c

## Purpose
`ioctl.c` implements two helper operations used by the main VIA fbdev ioctl dispatcher: returning static driver/chip identity and performing a legacy hotplug priority switch between DVI and CRT.

## Important APIs/Data Structures
The exported-to-driver functions are `viafb_ioctl_get_viafb_info(u_long arg)` and `viafb_ioctl_hotplug(int hres, int vres, int bpp)`. `viafb_ioctl_get_viafb_info()` fills `struct viafb_ioctl_info` with `VIAID`, `PCI_VIA_VENDOR_ID`, the chip device ID selected from `viaparinfo->chip_info->gfx_chip_name`, and driver version fields.

## Control Flow
The info helper zeroes the output struct, switches on the detected chip enum, and copies the result to userspace. The hotplug helper first checks whether a TMDS transmitter exists, senses DVI with `viafb_dvi_sense()`, switches global output flags to DVI when attached, otherwise falls back to CRT when current status is not already CRT.

## Dependencies
It includes `global.h` and depends on global driver state such as `viaparinfo`, `viafb_DeviceStatus`, `viafb_DVI_ON`, `viafb_CRT_ON`, `viafb_LCD_ON`, chip ID constants, and userspace copy helpers.

## Integration Points
`viafbdev.c` calls these helpers from the `VIAFB_GET_INFO` and `VIAFB_HOTPLUG` ioctl cases. Hotplug calls `viafb_set_iga_path()` to re-route the display engine after changing output status.

## Risks
The hotplug path ignores the `hres`, `vres`, and `bpp` arguments and mutates global state without explicit locking. The device-ID switch omits some newer chip enum cases handled elsewhere, so userspace identity can be incomplete.

## Test/Build Signals
Compile coverage needs `global.h` and ioctl struct definitions. Runtime tests should issue `VIAFB_GET_INFO` and `VIAFB_HOTPLUG` on hardware with and without DVI attached, checking userspace copy errors and output flag transitions.
