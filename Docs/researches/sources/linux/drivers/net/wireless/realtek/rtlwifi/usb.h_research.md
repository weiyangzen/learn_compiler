# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/usb.h

## Purpose
`usb.h` defines the common rtlwifi USB bus-layer interface and data structures. It supplies USB device ID helper macros, queue/endpoint constants, USB TX queue identifiers, endpoint mapping storage, runtime USB state, the main `struct rtl_usb`, and probe/disconnect declarations for USB chip drivers.

## Important APIs/data structures
- Constants and helpers:
  - `RTL_RX_DESC_SIZE`
  - `RTL_USB_DEVICE()`
  - `USB_HIGH_SPEED_BULK_SIZE`
  - `USB_FULL_SPEED_BULK_SIZE`
  - `RTL_USB_MAX_TXQ_NUM`
  - `RTL_USB_MAX_EP_NUM`
  - `RTL_USB_MAX_BULKOUT_NUM`
  - `RTL_USB_MAX_TX_URBS_NUM`
- Queue/state enums:
  - `enum rtl_txq`
  - `enum rtl_usb_state`
- Runtime structures:
  - `struct rtl_ep_map`
  - `struct _trx_info`
  - `struct rtl_usb`
  - `struct rtl_usb_priv`
- Inline/helper macros:
  - `_rtl_install_trx_info()`
  - `IS_USB_STOP()`, `IS_USB_START()`
  - `SET_USB_STOP()`, `SET_USB_START()`
  - `rtl_usbpriv()`, `rtl_usbdev()`
- Public lifecycle declarations:
  - `rtl_usb_probe()`
  - `rtl_usb_disconnect()`

## Control flow
- The header has no complex runtime flow. `_rtl_install_trx_info()` stores `struct rtl_usb *` and endpoint number into `ieee80211_tx_info::rate_driver_data` for later URB completion handling.
- USB state macros read or write the `rtlusb->state` field to gate TX/RX behavior.

## Dependencies
- Linux SKB declarations from `<linux/skbuff.h>`.
- USB, mac80211, rtlwifi, Bluetooth coexistence, ACM, work/tasklet, anchor, and queue types are expected through surrounding includes in users of this header.
- `rtl_usb_probe()` requires a chip-specific `struct rtl_hal_cfg`.

## Integration points
- Included by `usb.c` and USB chip driver modules.
- `RTL_USB_DEVICE()` is used in USB ID tables to attach a `rtl_hal_cfg` pointer as `driver_info`.
- `struct rtl_usb` is the shared bus state used by USB TX/RX initialization, URB callbacks, endpoint mapping, and chip-specific aggregation hooks.
- `rtl_usb_priv` embeds Bluetooth coexistence state alongside USB bus state in the private area allocated by `rtl_usb_probe()`.

## Risks
- `rate_driver_data` is reused to carry USB private state and endpoint number; this must not conflict with rate-control users during the lifetime of queued USB packets.
- Queue enum ordering must remain consistent with `skb_get_queue_mapping()` for BK/BE/VI/VO.
- Endpoint and URB count constants cap what hardware mappings can express; devices with unexpected endpoint layouts depend on mapping callbacks handling those limits.
- State macros are simple assignments with no locking, so callers must respect broader USB/mac80211 stop/start serialization.

## Test/build signals
- Successful USB chip-driver compilation confirms structure and prototype compatibility.
- USB ID tables using `RTL_USB_DEVICE()` should bind and pass the correct HAL config into `rtl_usb_probe()`.
- Runtime endpoint mapping, TX completion, and RX tasklet behavior indirectly validate `struct rtl_usb` fields and `_rtl_install_trx_info()` metadata.
