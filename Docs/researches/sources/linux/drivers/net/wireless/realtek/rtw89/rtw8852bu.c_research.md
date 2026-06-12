# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852bu.c

## Purpose

`rtw8852bu.c` is the USB bus registration shim for RTL8852BU devices. It binds a set of vendor/product USB IDs to `rtw8852b_chip_info`, supplies USB register and endpoint metadata, and registers a `usb_driver` using the common rtw89 USB probe/disconnect paths.

## Important APIs and Data Structures

- `rtw8852b_usb_info`: `struct rtw89_usb_info` defining USB control/register addresses, RX aggregation alignment, and bulk-out endpoint IDs for AC queues, management/high queues, and H2C.
- `rtw89_8852bu_info`: `struct rtw89_driver_info` connecting `.chip = &rtw8852b_chip_info` with the USB bus info.
- `rtw_8852bu_id_table`: USB device ID table using `USB_DEVICE_AND_INTERFACE_INFO` with vendor/product IDs from Realtek and several OEM vendors.
- `rtw_8852bu_driver`: `struct usb_driver` named by `KBUILD_MODNAME`, using `rtw89_usb_probe` and `rtw89_usb_disconnect`.
- `MODULE_DEVICE_TABLE`, `module_usb_driver`, and module metadata expose automatic USB binding.

## Control Flow

At module load, `module_usb_driver()` registers the USB driver. USB core matches devices against `rtw_8852bu_id_table`; each entry carries `rtw89_8852bu_info` through `driver_info`. Probe is delegated to `rtw89_usb_probe`, which can use the shared chip info and USB endpoint/register map. Disconnect is delegated to `rtw89_usb_disconnect`.

## Dependencies

Direct dependencies are Linux `module.h` and `usb.h`, plus local `rtw8852b.h`, `reg.h`, and `usb.h`. The file depends on common USB transport callbacks and register constants but contains no RF/MAC implementation logic.

## Integration Points

- USB ID matching for Realtek, Zyxel, ASUS, MSI, D-Link, and other listed vendor/product pairs.
- Common rtw89 USB transport through `rtw8852b_usb_info`.
- Shared RTL8852B chip behavior through `rtw8852b_chip_info`.
- Endpoint mapping integrates USB bulk-out pipes with rtw89 DMA queue identifiers.

## Risks

- Endpoint IDs are hard-coded by queue. Incorrect endpoint mapping can route traffic to the wrong USB pipe or break H2C delivery.
- RX aggregation alignment is set to 8; changing it without matching USB/HCI expectations can corrupt RX framing.
- USB ID entries use vendor-specific class/subclass/protocol `0xff`; devices exposing different interface descriptors would not match.
- This entry uses `rtw8852b_chip_info`, not `rtw8852bt_chip_info`; similar names make accidental variant swaps plausible.
- Unlike PCI entries, no explicit PM or error-handler hooks are present in this file, so USB lifecycle behavior is entirely in the shared USB layer.

## Test and Build Signals

- Build should validate USB info fields, queue identifiers, register constants, and common USB callback names.
- Plugging a listed USB ID should bind the module and enter `rtw89_usb_probe`.
- Runtime signals include successful H2C over bulk-out ID 2, data TX over AC endpoint IDs 3-6, management/high queue operation on IDs 0-1, RX aggregation with 8-byte alignment, and clean disconnect.
