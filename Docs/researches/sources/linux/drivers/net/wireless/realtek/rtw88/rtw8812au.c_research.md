# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8812au.c

## Purpose
This file is the USB bus glue for RTL8812AU-class devices. It binds a list of USB vendor/product/interface IDs to the common RTL8812A chip descriptor and registers a Linux USB driver that delegates probe and disconnect to the rtw88 USB core.

## Important APIs/Data Structures
The key data structure is `rtw_8812au_id_table[]`, a `struct usb_device_id` array populated with `USB_DEVICE_AND_INTERFACE_INFO()` entries. Every non-sentinel entry stores `.driver_info = (kernel_ulong_t)&rtw8812a_hw_spec`. `rtw_8812au_driver` is a `struct usb_driver` with `.name = KBUILD_MODNAME`, `.id_table = rtw_8812au_id_table`, `.probe = rtw_usb_probe`, and `.disconnect = rtw_usb_disconnect`.

## Control Flow
At module load, `module_usb_driver(rtw_8812au_driver)` registers the USB driver. When the USB core matches a listed device/interface tuple, it calls `rtw_usb_probe`; that probe path retrieves `driver_info` and initializes the device using `rtw8812a_hw_spec`. On unplug or driver removal, the USB core calls `rtw_usb_disconnect`.

## Dependencies
The file includes Linux USB/module headers plus `main.h`, `rtw8812a.h`, and `usb.h`. It depends on `RTW_USB_VENDOR_ID_REALTEK`, `rtw8812a_hw_spec`, and rtw88 USB core functions `rtw_usb_probe()` and `rtw_usb_disconnect()`.

## Integration Points
The module device table exposes supported USB IDs to kernel module autoloading. The shared RTL8812A implementation is integrated exclusively through the chip-info pointer in `driver_info`; no chip behavior is implemented locally. Supported IDs include Realtek IDs and several OEM IDs from NEC, Buffalo, I-O DATA, Belkin, ZyXEL, Logitec, Abocom, Netgear, ASUS, Sitecom, Hawking, WD, Linksys, Amped Wireless, EnGenius, D-Link, Planex, TRENDnet, TP-Link, Tenda, and Edimax.

## Risks
Incorrect or missing USB IDs prevent autoload/probe for affected adapters. Since all IDs share one chip descriptor, any listed device with incompatible hardware revision or interface behavior would enter the wrong initialization path. The broad class/subclass/protocol match values `0xff` assume vendor-specific interfaces and may need care if a composite device exposes multiple matching interfaces.

## Test/Build Signals
Build signals are successful references to `rtw8812a_hw_spec` and USB core symbols. Runtime signals include module alias generation from `MODULE_DEVICE_TABLE`, automatic driver binding for listed adapters, successful firmware/chip initialization through `rtw_usb_probe`, and clean disconnect handling.
