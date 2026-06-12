# Research: sources/linux/drivers/hid/hid-picolcd.h

## Purpose

This header defines the shared PicoLCD driver contract. It names the device, enumerates HID report ids and error codes, declares the per-device state, and exposes cross-file entry points for the PicoLCD core, framebuffer, backlight, LCD, LED, CIR, and debugfs modules.

## Important APIs and Data Structures

`struct picolcd_pending` represents an output report that expects a matching input response. It stores the outgoing report, received report, completion, raw response length, and response data.

`struct picolcd_data` is the central per-device structure. It contains the `hid_device`, firmware version, operation-mode delay, keypad state, optional `rc_dev`, optional `fb_info`, optional `lcd_device`, optional `backlight_device`, optional LED class devices, locking, a pending transaction pointer, and status flags `PICOLCD_BOOTLOADER`, `PICOLCD_FAILED`, and `PICOLCD_CIR_SHUN`.

`struct picolcd_fb_data` is enabled with framebuffer support and holds framebuffer synchronization, update rate, bpp, dirty/ready flags, and bitmap/vbitmap storage. The header also declares `picolcd_report()`, `picolcd_reset()`, and `picolcd_send_and_wait()`.

## Control Flow

The header organizes compile-time optionality. When a feature Kconfig symbol is enabled, it exposes real functions implemented by sibling files. When disabled, it provides static inline no-op or success stubs so `hid-picolcd_core.c` can call a stable set of helpers regardless of configuration.

The report id definitions are the common protocol vocabulary used by all PicoLCD modules. Core code uses key, version, reset, bootloader, and mode reports. Framebuffer code uses LCD command/data reports. Backlight, LCD, and LED modules use brightness, contrast, and LED state reports. Debugfs uses EEPROM and flash memory reports.

## Dependencies

The header assumes HID core types and conditionally references input, rc-core, fbdev, LCD, backlight, LED, debugfs, mutex, spinlock, and completion types through includes in consuming C files and kernel configuration. It is not standalone user-space API.

## Integration Points

Every listed `hid-picolcd_*` source file includes this header. It is the integration surface that lets the core probe path initialize optional subdevices and lets optional modules access the common HID device, locks, status flags, and report lookup helpers.

## Risks

Because optional stubs hide absent features, callers must still validate report pointers and runtime state. The debugfs section redefines `hid_hw_request()` under `CONFIG_DEBUG_FS` to inject report logging before the real request; changes here can affect every PicoLCD output path. Shared status bits and `pending` transaction state require consistent locking across all modules.

## Test and Build Signals

Build signals include successful compilation across combinations of `CONFIG_HID_PICOLCD_FB`, `BACKLIGHT`, `LCD`, `LEDS`, `CIR`, and `DEBUG_FS`. Runtime evidence is that the same core driver can probe LCD and bootloader products while only registering feature subdevices enabled in the kernel configuration.
