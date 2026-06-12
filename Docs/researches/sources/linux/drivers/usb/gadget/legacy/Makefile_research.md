# Research: sources/linux/drivers/usb/gadget/legacy/Makefile

## Purpose
This Makefile maps legacy precomposed gadget Kconfig symbols to module objects and sets include paths needed by legacy gadget source files.

## Important APIs and Data Structures
The file defines per-module object variables such as `g_audio-y := audio.o`, `g_ether-y := ether.o`, `g_cdc-y := cdc2.o`, `g_hid-y := hid.o`, and `g_acm_ms-y := acm_ms.o`. It uses `obj-$(CONFIG_...) += ...` assignments for build inclusion. `ccflags-y` adds gadget, UDC, and function include directories.

## Control Flow
Kbuild evaluates the selected `CONFIG_USB_*` symbols and builds the corresponding built-in objects or modules. The per-target `*-y` variables identify the source object that forms each composite gadget module.

## Dependencies
It depends on Kbuild conventions, the Kconfig symbols from `legacy/Kconfig`, and headers from `drivers/usb/gadget/`, `drivers/usb/gadget/udc/`, and `drivers/usb/gadget/function/`.

## Integration Points
The Makefile is the build bridge between Kconfig selections and legacy gadget C files. It also names the module outputs documented in Kconfig help, such as `g_zero.o`, `g_audio.o`, `g_ether.o`, `g_ffs.o`, and `raw_gadget.o`.

## Risks
Object names must stay aligned with Kconfig symbols and source filenames. Missing include paths would break legacy files that include function headers such as `u_ether.h`, `u_serial.h`, or `u_hid.h`.

## Test and Build Signals
Build signals include selected legacy gadget modules appearing in the build output and compiling with access to function headers. A targeted build for each `CONFIG_USB_*` symbol validates the object mapping.
