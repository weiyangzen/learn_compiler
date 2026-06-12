# Research: sources/linux/drivers/media/usb/dvb-usb/Makefile

## Purpose
This Makefile maps legacy DVB USB Kconfig symbols to composite module objects and supplies include paths for frontend, tuner, and common media headers.

## Important APIs/Data Structures
The central object list is `dvb-usb-objs`, which builds the common `dvb-usb.o` framework from firmware, init, URB, I2C, DVB, remote, and USB URB components. Per-driver object variables such as `dvb-usb-a800-objs := a800.o` map driver modules to source files. `obj-$(CONFIG_...)` lines conditionally include modules.

## Control Flow
Make control flow is configuration-driven. When a Kconfig symbol is `y` or `m`, the matching `obj-$(CONFIG_...)` assignment includes the module. `ifeq ($(CONFIG_DVB_USB_CXUSB_ANALOG),y)` conditionally adds analog support to the CXUSB object list.

## Dependencies
It depends on Kbuild, Kconfig symbols from `Kconfig`, and source files in the same directory. Include paths add `drivers/media/dvb-frontends`, `drivers/media/tuners`, and `drivers/media/common`.

## Integration Points
The Makefile is the build bridge between Kconfig options and driver C files. For the listed `a800.c`, `CONFIG_DVB_USB_A800` creates `dvb-usb-a800.o`.

## Risks
Object list ordering matters for composite modules. Missing include paths can break tuner/frontend header resolution. Kconfig and Makefile symbol mismatches can make options visible but unbuildable, or leave source files orphaned.

## Test/Build Signals
Build validation includes enabling selected symbols as modules and built-ins, confirming generated module names, and checking that common framework objects are linked once. `make M=drivers/media/usb/dvb-usb` with relevant configs should compile the requested objects.
