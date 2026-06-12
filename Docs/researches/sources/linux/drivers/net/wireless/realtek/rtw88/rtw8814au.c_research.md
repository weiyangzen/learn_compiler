# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8814au.c

## Purpose

This file is the USB bus binding for Realtek RTL8814AU-class devices. It registers a Linux `usb_driver`, matches Realtek and OEM USB IDs that use the RTL8814A chipset, and routes all matched devices into the common rtw88 USB probe path with `rtw8814a_hw_spec`.

## Important APIs/Data Structures

- `rtw_8814au_id_table` is a `struct usb_device_id` table using `USB_DEVICE_AND_INTERFACE_INFO(..., 0xff, 0xff, 0xff)` for vendor-specific interfaces.
- Each ID entry sets `.driver_info = (kernel_ulong_t)&(rtw8814a_hw_spec)`.
- The table covers Realtek `0x0bda:0x8813` via `RTW_USB_VENDOR_ID_REALTEK` plus OEM IDs from vendors including ELECOM, Netgear, ASUS, D-Link, TRENDnet, TP-Link, and Edimax-style IDs.
- `rtw_8814au_driver` uses shared `.probe = rtw_usb_probe` and `.disconnect = rtw_usb_disconnect`.
- `MODULE_DEVICE_TABLE(usb, ...)` provides USB module alias metadata.

## Control Flow

At module load, `module_usb_driver` registers the USB driver. When a matching vendor/product/interface triple is enumerated, the USB core calls `rtw_usb_probe`, which receives the `driver_info` chip descriptor pointer and initializes the rtw88 USB transport for RTL8814A. Disconnect events are delegated to `rtw_usb_disconnect`; there is no file-local suspend/resume or shutdown logic.

## Dependencies

The file depends on Linux USB and module headers, rtw88 common declarations from `main.h`, the shared USB transport from `usb.h`, and `rtw8814a.h` for the chip descriptor declaration. It requires the RTL8814A core implementation and tables to be linked into the module set.

## Integration Points

This wrapper integrates USB device enumeration with the shared RTL8814A chip support. It is intentionally table-driven: adding or removing supported dongles is done through the USB ID table, while initialization, firmware, table loading, TX/RX descriptors, and coexistence behavior come from the common USB core and `rtw8814a_hw_spec`.

## Risks

- The wildcard vendor-specific interface match is appropriate for these Realtek devices, but an incorrect OEM ID could bind unsupported hardware.
- Missing OEM IDs leave otherwise-compatible adapters unbound.
- All devices share one chip descriptor; board-specific differences must be covered by efuse/RFE handling in the chip support rather than by this wrapper.

## Test/Build Signals

Build signals include successful compilation with USB rtw88 support and generated USB module aliases for each table entry. Runtime signals include correct module autoload for each supported ID, `rtw_usb_probe` receiving `rtw8814a_hw_spec`, successful firmware/table initialization, and clean `rtw_usb_disconnect` behavior on unplug.
