# Research: sources/linux/drivers/video/fbdev/via/ioctl.h

## Purpose
`ioctl.h` defines the legacy private VIA fbdev ioctl ABI: command numbers, device-state bit masks, user-visible structs, and prototypes for the helper implementation in `ioctl.c`.

## Important APIs/Data Structures
Important command constants include `VIAFB_GET_INFO`, `VIAFB_HOTPLUG`, `VIAFB_GET_RESOLUTION`, `VIAFB_GET_SAMM_INFO`, output on/off commands, gamma commands, and panel-position/size commands. Data structures include `device_t`, `viafb_ioctl_info`, `viafb_ioctl_mode`, `viafb_ioctl_samm`, `viafb_driver_version`, `viafb_ioctl_lcd_attribute`, `viafb_ioctl_setting`, `_UTFunctionCaps`, `_POSITIONVALUE`, and `_panel_size_pos_info`.

## Control Flow
This header does not run logic. It determines how `viafbdev.c` dispatches private ioctl commands and how data is copied between kernel and userspace.

## Dependencies
It relies on Linux fixed-width types through included translation units and declares `viafb_LCD_ON` and `viafb_DVI_ON` externs. The fallback `__user` definition allows use in contexts where sparse annotations are not already present.

## Integration Points
`viafbdev.c` includes this through `global.h` and uses nearly every struct in its ioctl switch. Userspace tools compiled against this ABI depend on the command values and struct layout staying stable.

## Risks
The ABI uses raw numeric ioctl values rather than `_IO*()` encoding, has packed-looking bitfields without explicit packing, and includes several obsolete or stubbed operations. Layout changes can break userspace compatibility.

## Test/Build Signals
Build validation catches struct/prototype mismatches. ABI validation should exercise each supported ioctl with 32-bit and 64-bit userspace expectations, especially structs containing bitfields, shorts, and fixed-size reserved arrays.
