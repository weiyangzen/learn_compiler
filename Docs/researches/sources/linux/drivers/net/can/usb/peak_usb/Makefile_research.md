# Research: sources/linux/drivers/net/can/usb/peak_usb/Makefile

## Purpose
This Makefile defines the composite build for PEAK-System USB CAN support. It selects `peak_usb.o` when `CONFIG_CAN_PEAK_USB` is enabled and lists the implementation objects that form the module.

## Important APIs and Data Structures
The build variables are `obj-$(CONFIG_CAN_PEAK_USB)` and `peak_usb-y`. The aggregate object is composed from `pcan_usb_core.o`, `pcan_usb.o`, `pcan_usb_pro.o`, and `pcan_usb_fd.o`, representing common PEAK USB core code and multiple device-family backends.

## Control Flow
There is no runtime control flow in this file. Kbuild evaluates the Kconfig symbol and links the listed objects into one `peak_usb` driver object. Runtime registration, USB ID matching, and device-specific behavior live in the listed C files, not in this Makefile.

## Dependencies
The file depends on the Kbuild object aggregation syntax and the `CONFIG_CAN_PEAK_USB` Kconfig symbol. It also depends indirectly on the listed source files continuing to provide the symbols expected by the common PEAK USB core.

## Integration Points
This is the build integration point for PEAK USB CAN support under the CAN USB driver directory. It groups common core, classic PEAK USB, PEAK USB Pro, and PEAK USB FD support into one module selected by a single Kconfig option.

## Risks
If a listed object is removed, renamed, or no longer matches the symbol dependencies of the PEAK driver, the module link fails. If a new PEAK backend is added without updating `peak_usb-y`, it will not be included in the driver even if source code exists. Since the file is only three lines, these build-list synchronization issues are the primary risk.

## Test and Build Signals
The main signal is a successful kernel or module build with `CONFIG_CAN_PEAK_USB=m` or `y`, producing `peak_usb.o` from all four listed objects. Runtime confidence would come from the resulting module probing classic, Pro, and FD PEAK USB adapters, which confirms the aggregate object contains all expected backend code.
