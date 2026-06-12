# Research: sources/linux/drivers/media/usb/as102/as102_fw.h

## Purpose
This header defines the AS102 firmware packet format and exposes firmware upload entry points to the rest of the driver.

## Important APIs/data structures
`MAX_FW_PKT_SIZE` is fixed at 64 bytes. `struct as10x_raw_fw_pkt` contains a four-byte address and payload bytes sized to fit the packet. `struct as10x_fw_pkt_t` overlays the first two bytes as either a request or length field, followed by raw address/data. The header exports `dual_tuner` and declares `as102_fw_upload()` under `__KERNEL__`.

## Control flow
The header is passive, but its packet layout is populated by `as102_fw.c` while parsing Intel HEX records. USB upload sends the first two request bytes plus address/data through the low-level `upload_fw_pkt` callback.

## Dependencies
The declaration of `as102_fw_upload()` depends on `struct as10x_bus_adapter_t`, which is supplied by the AS102 driver headers that include this file.

## Integration points
`as102_drv.c` uses `as102_fw_upload()` during DVB registration. `as102_usb_drv.c` supplies the `upload_fw_pkt` operation that sends these packets over bulk endpoint 1.

## Risks
The packet structures are packed and ABI-sensitive. Any size change can break the firmware upload protocol. The `dual_tuner` external couples firmware selection to a module parameter defined outside the firmware file.

## Test/build signals
Build checks should confirm that the firmware header is included with a visible `struct as10x_bus_adapter_t`. Runtime checks are the same as firmware upload: both selected firmware blobs should be transferred without short bulk writes or upload errors.
