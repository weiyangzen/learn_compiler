# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822cu.c

## Purpose
This file is the USB glue module for RTL8822CU-family devices. It lists supported USB IDs and hands matching interfaces to the common rtw88 USB transport with the RTL8822C hardware specification.

## Important APIs/Data Structures
- `rtw_8822cu_id_table` matches several Realtek USB product IDs plus vendor-specific devices, including a D-Link AC13U rev. A1 entry.
- Each ID entry sets `.driver_info = &rtw8822c_hw_spec`.
- `rtw8822cu_probe()` is a minimal wrapper around `rtw_usb_probe()`.
- `rtw_8822cu_driver` wires `.probe` to the wrapper and `.disconnect` to `rtw_usb_disconnect`.

## Control Flow
USB core matches a device/interface entry, calls `rtw8822cu_probe`, and the shared USB transport allocates/registers the mac80211 device. Disconnect is delegated to `rtw_usb_disconnect`. There are no file-local power-management or data-path branches.

## Dependencies
The file depends on Linux USB/module APIs, `main.h`, `rtw8822c.h`, and `usb.h`. The common USB layer supplies transport state, endpoint parsing, TX/RX workqueues, and register operations.

## Integration Points
This module is the autoload and device-ID integration point for RTL8822CU over USB. The `driver_info` pointer is the contract between USB enumeration and RTL8822C chip setup.

## Risks
USB matching uses vendor/class/interface wildcards (`0xff`) for the listed products, so ID accuracy matters. Missing IDs prevent supported dongles from binding, while overly broad IDs could bind incompatible devices.

## Test/Build Signals
Build signals are successful USB module compilation and `MODULE_DEVICE_TABLE(usb, ...)` output. Runtime signals are device autoload, successful `rtw_usb_probe`, endpoint parsing, firmware download, interface registration, and clean disconnect.
