# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8821au.c

## Purpose

This file is the USB bus binding for RTL8821AU and RTL8811AU wireless adapters. It matches a broad set of Realtek and OEM USB IDs, attaches the shared `rtw8821a_hw_spec` chip descriptor to each match, and delegates probe/disconnect behavior to the common rtw88 USB transport.

## Important APIs/Data Structures

- `rtw_8821au_id_table` is a `struct usb_device_id` table with vendor-specific interface matching.
- Realtek IDs include `0x0811`, `0x0820`, `0x0821`, `0x8822`, `0x0823`, and `0xa811`.
- OEM IDs include Buffalo, I-O DATA, ELECOM, Netgear, HAWKING, D-Link, Planex, TRENDnet, TP-Link, Obihai, and Edimax entries.
- Every entry sets `.driver_info = (kernel_ulong_t)&(rtw8821a_hw_spec)`.
- `rtw_8821au_driver` uses `.probe = rtw_usb_probe` and `.disconnect = rtw_usb_disconnect`.
- `MODULE_DEVICE_TABLE(usb, ...)` and `module_usb_driver(...)` provide module aliasing and registration.

## Control Flow

At module load, the USB driver registers with the kernel. On matching USB enumeration, the USB core invokes `rtw_usb_probe`; rtw88 USB code reads the `driver_info` descriptor pointer and initializes the adapter as RTL8821A/RTL8811A. On unplug or device removal, `rtw_usb_disconnect` tears down the rtw88 USB instance.

## Dependencies

The file depends on Linux module/USB APIs, `main.h` for core rtw88 definitions and `RTW_USB_VENDOR_ID_REALTEK`, `rtw8821a.h` for `rtw8821a_hw_spec`, and `usb.h` for shared USB probe/disconnect functions. The chip implementation in `rtw8821a.c` and tables in `rtw8821a_table.c` must be available at link time.

## Integration Points

This is the primary bus-level entry for the `rtw8821a_hw_spec` chip descriptor. It does not contain PHY or MAC programming logic; all device-specific setup is selected by the descriptor and the common USB transport after ID match.

## Risks

- Vendor-specific wildcard interface matching must be kept accurate; an incorrect product ID can bind incompatible hardware.
- Missing OEM IDs prevent module autoload for otherwise-supported adapters.
- The description covers both 8821AU and 8811AU; board differences must be resolved by efuse/RFE handling under one shared chip descriptor.
- Any USB transport regression affects every ID in this table because no local probe customization exists.

## Test/Build Signals

Build signals include generated USB modaliases for all listed IDs and successful linkage against `rtw8821a_hw_spec`. Runtime signals include module autoload on supported adapters, successful firmware load of `rtw88/rtw8821a_fw.bin`, stable USB TX aggregation using the chip descriptor's settings, and clean disconnect behavior.
