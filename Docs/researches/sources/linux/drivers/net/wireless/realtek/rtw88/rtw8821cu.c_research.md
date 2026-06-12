# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8821cu.c

## Purpose

`rtw8821cu.c` is the USB bus binding module for RTL8821CU-family adapters. It lists Realtek and rebadged USB product IDs, associates each with the shared RTL8821C hardware specification, and delegates USB probe/disconnect to the common rtw88 USB layer.

## Important APIs/data structures

- `rtw_8821cu_id_table[]`: `struct usb_device_id` table using `USB_DEVICE_AND_INTERFACE_INFO` for Realtek product IDs `0x2006`, `0x8731`, `0x8811`, `0xb820`, `0xb82b`, `0xc80c`, `0xc811`, `0xc820`, `0xc821`, `0xc82a`, and `0xc82b`, plus D-Link `0x2001:0x331d`, Edimax `0x7392:0xc811`, Edimax `0x7392:0xd811`, and Mercusys `0x2c4e:0x0105`.
- Each ID entry stores `&rtw8821c_hw_spec` in `.driver_info`.
- `MODULE_DEVICE_TABLE(usb, rtw_8821cu_id_table)`: exports USB modalias data.
- `rtw_8821cu_probe()`: thin wrapper that calls `rtw_usb_probe(intf, id)`.
- `rtw_8821cu_driver`: `struct usb_driver` with `.probe = rtw_8821cu_probe` and `.disconnect = rtw_usb_disconnect`.
- `module_usb_driver(rtw_8821cu_driver)`: module registration helper.

## Control flow

USB enumeration matches on vendor/product plus vendor-specific interface class/subclass/protocol `0xff/0xff/0xff`. The kernel calls `rtw_8821cu_probe`, which immediately delegates to the common USB probe. The common path reads `id->driver_info` to pick `rtw8821c_hw_spec`. Disconnect events go to `rtw_usb_disconnect`.

## Dependencies

The file includes Linux module and USB headers plus local `main.h`, `rtw8821c.h`, and `usb.h`. It depends on `RTW_USB_VENDOR_ID_REALTEK`, the shared RTL8821C chip descriptor, and common rtw88 USB transport code.

## Integration points

This is the USB-facing registration point for many RTL8821CU retail adapter IDs. Its ID table controls module autoloading and determines which devices reach the rtw88 USB stack. The shared hardware spec links those devices to RTL8821C firmware, tables, and operations.

## Risks

- USB ID coverage is the primary maintenance risk; missing IDs leave compatible dongles unsupported.
- Entries match vendor-specific interfaces broadly, so product IDs must be precise to avoid binding the wrong interface.
- The local probe wrapper adds no logic today; any USB-specific RTL8821CU quirk must be added here or in common USB/chip code.

## Test/build signals

Build should resolve `rtw8821c_hw_spec`, `rtw_usb_probe`, and `rtw_usb_disconnect`. Runtime signals include correct USB modalias autoloading, probe success for listed product IDs, firmware load through the RTL8821C spec, and clean disconnect handling.
