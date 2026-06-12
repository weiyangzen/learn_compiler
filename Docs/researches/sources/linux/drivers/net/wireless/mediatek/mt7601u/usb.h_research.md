# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/usb.h

## Purpose
This header defines MT7601U USB transport constants, vendor request IDs, endpoint indices, URB status filtering, USB-device conversion, and public USB/register helper prototypes.

## Important APIs/data structures
- Firmware constants include `MT7601U_FIRMWARE` and `MT7601U_FIRMWARE_PATHS`.
- Vendor request constants include request retry count, timeout, reset mode, and `MT_VEND_BUF`.
- `enum mt_vendor_req` defines vendor request IDs for device mode, writes, multi-read, and FCE writes.
- `enum mt_usb_ep_in` and `enum mt_usb_ep_out` define logical endpoint indices used throughout the driver.
- `mt7601u_to_usb_dev()` and `mt7601u_urb_has_error()` are inline helpers.

## Control flow
The header has no executable flow, but it constrains USB control flow in `usb.c` and MCU/DMA code. Endpoint indices chosen here are used when submitting URBs and command responses. `mt7601u_urb_has_error()` defines which URB statuses are treated as real transfer errors versus normal teardown statuses.

## Dependencies
It includes `mt7601u.h` for device and DMA buffer types and relies on Linux USB URB types through that include chain.

## Integration points
`mcu.c` uses firmware and command endpoint constants. `usb.c` implements all declared helpers. DMA code can use endpoint indices and URB helpers for data transfer. All register access outside `usb.c` goes through prototypes declared here or through `mt7601u.h` wrappers.

## Risks
Changing endpoint enum order can route traffic to the wrong USB pipe. `MT7601U_FIRMWARE_PATHS` depends on the local firmware path array existing in `mcu.c`, so moving that array requires preserving visibility assumptions. URB error filtering affects teardown behavior and timeout reporting.

## Test/build signals
Compilation validates endpoint enum usage and helper prototypes. Runtime validation includes successful endpoint assignment, firmware load from `mt7601u.bin`, and no false error reports when URBs are killed during disconnect.
