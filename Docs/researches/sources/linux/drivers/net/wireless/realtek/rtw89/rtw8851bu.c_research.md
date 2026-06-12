# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8851bu.c

## Purpose

`rtw8851bu.c` is the USB bus binding module for Realtek RTL8851BU-class devices. It maps USB vendor/product/interface IDs to the shared RTL8851B chip implementation and supplies USB-specific register and endpoint configuration to the common `rtw89` USB layer.

The file is intentionally thin: chip behavior lives behind `rtw8851b_chip_info`, while USB probe/disconnect, URB handling, and HCI operations are delegated to common USB driver code.

## Important APIs and Data Structures

`rtw8851b_usb_info` is a `static const struct rtw89_usb_info`. It names USB/MAC/HCI register addresses, sets receive aggregation alignment to 8 bytes, and maps `rtw89` DMA queues to USB bulk-out endpoint IDs. The endpoint mapping assigns ACH0-ACH3 to bulkout IDs 3-6, management/high-priority queues to 0 and 1, and H2C firmware commands to 2.

`rtw89_8851bu_info` is a `struct rtw89_driver_info` that binds `rtw8851b_chip_info` to the USB info table.

`rtw_8851bu_id_table` declares supported USB devices using `USB_DEVICE_AND_INTERFACE_INFO(..., 0xff, 0xff, 0xff)`. It includes Realtek IDs `0x0bda:0xb831` and `0x0bda:0xb851`, plus named D-Link, TP-Link, and Edimax product IDs.

`rtw_8851bu_driver` is the Linux `struct usb_driver` registered by `module_usb_driver()`.

## Control Flow

At module load, `module_usb_driver()` registers the USB driver. When the USB core sees a matching vendor/product/interface tuple, it calls `rtw89_usb_probe`. The match table supplies `rtw89_8851bu_info` through `driver_info`, so the common probe can combine the RTL8851B chip definition with this USB endpoint/register layout.

USB disconnect calls `rtw89_usb_disconnect`. All normal data-path behavior after probe flows through common `rtw89` USB code using the endpoint map and register addresses from `rtw8851b_usb_info`.

## Dependencies

The file depends on Linux module and USB APIs through `<linux/module.h>` and `<linux/usb.h>`.

Driver-local dependencies are:

- `rtw8851b.h` for `rtw8851b_chip_info`.
- `reg.h` for USB/HCI register addresses.
- `usb.h` for `struct rtw89_usb_info`, common USB probe/disconnect functions, DMA queue IDs, and USB HCI support.

## Integration Points

The Linux USB subsystem integrates through `MODULE_DEVICE_TABLE(usb, ...)`, `struct usb_driver`, and `module_usb_driver()`.

The `rtw89` core integrates through `struct rtw89_driver_info`, with `.chip` selecting RTL8851B behavior and `.bus.usb` selecting this file's USB transport configuration.

The endpoint map is the main runtime integration surface. It connects logical driver queues such as access categories, management/high-priority queues, and H2C commands to USB bulk endpoints expected by the device firmware and hardware.

## Risks

Endpoint numbering is a hardware and firmware contract. If the `bulkout_id` mapping is wrong, traffic classes or firmware commands can be sent to the wrong endpoint, causing stalls, dropped packets, or firmware command timeouts.

The match table uses vendor-specific interface class/subclass/protocol `0xff`. This is normal for vendor devices, but it means overly broad product entries could bind unexpected interfaces if a composite device exposes multiple compatible vendor-specific interfaces under the same product ID.

The file has no `.suspend`, `.resume`, or reset callbacks in `struct usb_driver`; those must be handled by common USB infrastructure if supported. Changes in common power-management expectations could require this wrapper to grow hooks.

The USB info table contains only one receive aggregation alignment value. Any device variant requiring different alignment or endpoint layout would need a variant mechanism or separate entry.

## Test/Build Signals

Build signals include successful compilation with USB support and exported modaliases for each listed USB ID.

Probe signals include binding known devices such as `0bda:b831`, `0bda:b851`, `2001:332a`, `3625:010b`, or `7392:e611` to `rtw_8851bu`, successful `rtw89_usb_probe`, and successful firmware/chip initialization through `rtw8851b_chip_info`.

Runtime signals should cover H2C command delivery on endpoint 2, TX on each configured access-category endpoint, RX aggregation alignment, disconnect cleanup, module unload, and sustained traffic without USB stalls or queue starvation.
