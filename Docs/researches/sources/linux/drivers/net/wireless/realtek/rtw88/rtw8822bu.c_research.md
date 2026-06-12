# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822bu.c

## Purpose
This file is the USB module wrapper for Realtek RTL8822BU devices and compatible retail USB adapters. It advertises a broad USB device-ID table and routes matching interfaces to the common `rtw88` USB transport using the RTL8822B hardware specification.

## Important APIs/Data Structures
- `rtw_8822bu_id_table` is a `struct usb_device_id` array matching many vendor/product IDs with vendor-specific interface class/subclass/protocol values.
- Each entry stores `&rtw8822b_hw_spec` in `.driver_info`, which is the USB-side equivalent of passing chip information to the shared probe layer.
- `rtw8822bu_probe()` is a thin wrapper that calls `rtw_usb_probe(intf, id)`.
- `rtw_8822bu_driver` is the `struct usb_driver` with `.probe` and `.disconnect` wired to common helpers.
- `module_usb_driver(rtw_8822bu_driver)` registers module init/exit code and `MODULE_DEVICE_TABLE(usb, ...)` provides autoload aliases.

## Control Flow
When a USB interface matches one of the listed IDs, the kernel calls `rtw8822bu_probe`, which immediately delegates to `rtw_usb_probe`. The shared USB probe reads `.driver_info`, initializes the common `rtw88` core with the RTL8822B hardware spec, and handles endpoint/firmware/device setup outside this file. Disconnect events are handled by `rtw_usb_disconnect`.

## Dependencies
This file depends on Linux USB and module infrastructure plus local `main.h`, `rtw8822b.h`, and `usb.h`. It depends on `RTW_USB_VENDOR_ID_REALTEK` and common USB helper callbacks from the `rtw88` USB layer. It also assumes all listed third-party vendor/product IDs are RTL8822BU-compatible.

## Integration Points
The major integration surface is the USB modalias table: Realtek, Edimax, ASUS, D-Link, Linksys, TP-Link, Netgear, Hawking, LiteOn, TRENDnet, ELECOM, Mercusys, and Buffalo IDs are routed into the same RTL8822B USB path. The wrapper connects those IDs to `rtw8822b_hw_spec` and leaves transport behavior to `rtw_usb_probe`/`rtw_usb_disconnect`.

## Risks
The large ID table is the primary maintenance risk. A wrong ID can bind non-RTL8822BU hardware to this driver, while a missing ID prevents autoload for a supported adapter. Formatting inconsistencies in table entries are low risk but can make review harder. Because `rtw8822bu_probe` adds no validation, any compatibility mistake flows directly into the shared USB initialization path.

## Test/Build Signals
Build signals include successful compilation and generated USB module aliases for every table entry. Runtime signals include autoload on supported adapters, successful USB probe with the RTL8822B chip spec, stable disconnect handling, and successful firmware load and network interface creation through the shared `rtw88` USB stack.
