# Research: sources/linux/drivers/net/wireless/ath/ath9k/hif_usb.h

## Purpose

`hif_usb.h` defines the USB transport constants, firmware names, pipe numbers, buffer limits, state flags, and core data structures used by the ath9k_htc USB host-interface implementation.

## Important APIs/Data Structures

- Firmware names and version bounds include legacy `htc_7010.fw`/`htc_9271.fw`, `MAJOR_VERSION_REQ`, minor range 3 to 4, and module firmware paths under `ath9k_htc`.
- Device/firmware constants distinguish AR7010-style devices and firmware load/text addresses.
- USB stream tags are `ATH_USB_RX_STREAM_MODE_TAG` and `ATH_USB_TX_STREAM_MODE_TAG`.
- Buffer/URB limits include TX/RX URB counts, TX aggregation count, max TX/RX sizes, register-in/out counts, and pipe numbers.
- `struct tx_buf`, `struct rx_buf`, `struct hif_usb_tx`, `struct cmd_buf`, and `struct hif_device_usb` define all USB transport state.
- Public functions are `ath9k_hif_usb_init`, `ath9k_hif_usb_exit`, and `ath9k_hif_usb_dealloc_urbs`.

## Control Flow

The header itself does not execute, but its structures drive USB control flow: probe allocates `hif_device_usb`, firmware setup fills firmware fields and completion state, TX queues use `hif_usb_tx` plus `tx_buf` pools, RX/control URBs use `rx_buf`, and teardown walks anchors and deallocates URBs.

## Dependencies

It depends on Linux USB, SKB, list, completion, and spinlock types through included users, plus ath9k device IDs such as `AR9280_USB`, `AR9287_USB`, and `STORAGE_DEVICE`. The external `htc_use_dev_fw` module parameter is used by firmware selection.

## Integration Points

`hif_usb.c` is the main consumer. `htc.h` includes this header so the broader HTC driver can see transport definitions. Module firmware declarations in the C file rely on the path macros defined here, and suspend/disconnect paths use `ath9k_hif_usb_dealloc_urbs`.

## Risks

Changing limits or pipe constants can break firmware protocol assumptions or endpoint validation. `struct hif_device_usb` owns many async resources, so field lifetime must stay aligned with URB callbacks and firmware callbacks. Firmware version constants define fallback behavior and user-visible file names; incorrect values cause probe failures.

## Test/Build Signals

Build signals are successful inclusion from `htc.h` and `hif_usb.c`, plus correct module firmware strings. Runtime signals include endpoint validation matching the defined pipe numbers, firmware lookup using the generated paths, and TX/RX queue counters respecting the configured limits.
