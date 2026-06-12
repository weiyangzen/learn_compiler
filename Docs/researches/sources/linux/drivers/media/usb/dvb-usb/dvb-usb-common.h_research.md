# Research: sources/linux/drivers/media/usb/dvb-usb/dvb-usb-common.h

## Purpose
This internal header centralizes common declarations and debug macros for the dvb-usb library implementation files. It wraps `dvb-usb.h` with the library log prefix and exposes prototypes for firmware, power, URB, I2C, DVB adapter/frontend, and remote lifecycle helpers.

## Important APIs/Data Structures
- Debug macros `deb_info`, `deb_xfer`, `deb_pll`, `deb_ts`, `deb_err`, `deb_rc`, `deb_fw`, `deb_mem`, and `deb_uxfer` gate logs through `dvb_usb_debug`.
- Extern globals `dvb_usb_debug` and `dvb_usb_disable_rc_polling` are defined in `dvb-usb-init.c`.
- Function prototypes include `dvb_usb_download_firmware`, `dvb_usb_device_power_ctrl`, URB helper declarations, adapter stream init/exit, I2C init/exit, DVB adapter/frontend init/exit, and remote init/exit.

## Control Flow
The header has no runtime flow. It shapes compilation dependencies between the common implementation files so each can call shared lifecycle functions without exposing them as public driver APIs.

## Dependencies
It defines `DVB_USB_LOG_PREFIX` as `dvb-usb` and includes `dvb-usb.h`. It assumes lower-level URB helpers such as `usb_urb_init`, `usb_urb_exit`, `usb_urb_submit`, and `usb_urb_kill` are available elsewhere in the dvb-usb support code.

## Integration Points
All common library files in this work item include this header: initialization, firmware loading, I2C setup, DVB registration, remote handling, and URB streaming. Device drivers generally include their own headers rather than this internal common header.

## Risks
Changing debug bit assignments affects module-parameter diagnostics across the library. Moving prototypes between public and internal headers can break device drivers or common object builds. The URB helper prototypes are external to this subset, so signature drift must be coordinated with their implementation.

## Test/Build Signals
Build signal is successful compilation of the dvb-usb common objects. Runtime signal is correct debug-module behavior and successful cross-calls among firmware, init, I2C, DVB, remote, and URB modules.
