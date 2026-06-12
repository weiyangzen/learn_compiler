# Research: sources/linux/drivers/media/usb/gspca/m5602/Makefile

## Purpose
This Makefile builds the ALi m5602 gspca composite driver from a bridge core plus multiple sensor-specific source objects.

## Important APIs/Data Structures
Kbuild variables include `obj-$(CONFIG_USB_M5602)`, `gspca_m5602-objs`, and `ccflags-y`. The composite object list includes `m5602_core.o`, `m5602_ov9650.o`, `m5602_ov7660.o`, `m5602_mt9m111.o`, `m5602_po1030.o`, `m5602_s5k83a.o`, and `m5602_s5k4aa.o`.

## Control Flow
There is no runtime control flow. Kbuild expands the object list when `CONFIG_USB_M5602` is enabled and links them into the `gspca_m5602` module or built-in object.

## Dependencies
The Makefile depends on `CONFIG_USB_M5602` and the gspca include path. `ccflags-y` adds `drivers/media/usb/gspca` to the include search path so bridge and sensor files can include common gspca headers.

## Integration Points
The file is paired with `m5602/Kconfig` and the m5602 bridge/sensor headers. The composite list must match implementation files and exported symbols among the m5602 bridge and sensors.

## Risks
Removing or renaming any listed object without updating cross-file declarations will cause link failures. Adding sensor files without listing them here leaves code unused. Include path changes in the media tree can break local header resolution.

## Test/Build Signals
Build validation should enable `CONFIG_USB_M5602` as both module and built-in. Useful failure signals are missing object files, unresolved sensor symbols, or inability to include `gspca.h`.
