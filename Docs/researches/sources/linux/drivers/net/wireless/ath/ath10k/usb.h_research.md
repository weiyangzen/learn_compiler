# Research: sources/linux/drivers/net/wireless/ath/ath10k/usb.h

## Purpose

`usb.h` defines the private USB transport contract used by the ath10k USB implementation. It names the supported USB endpoint addresses, diagnostic vendor request formats, logical pipe identifiers, pipe state, device-private state, and per-URB context records consumed by `usb.c`.

## Important APIs/Data Structures

- `TX_URB_COUNT`, `RX_URB_COUNT`, and `ATH10K_USB_RX_BUFFER_SIZE` set the default per-pipe URB context pool sizes and RX buffer size.
- `ATH10K_USB_EP_ADDR_APP_*` constants define the expected USB endpoint addresses for control, data, data2, interrupt, and low/medium/high priority transmit endpoints.
- `ATH10K_USB_CONTROL_REQ_*` constants define vendor control request IDs for BMI command/response and diagnostic command/response exchanges.
- `ath10k_usb_ctrl_diag_cmd_write`, `ath10k_usb_ctrl_diag_cmd_read`, and `ath10k_usb_ctrl_diag_resp_read` are packed little-endian payload structures for diagnostic register read/write operations.
- `enum ath10k_usb_pipe_id` defines logical pipe IDs from TX control through RX interrupt, plus `ATH10K_USB_PIPE_MAX`.
- `struct ath10k_usb_pipe` stores the URB context free list, submitted URB anchor, counters, endpoint metadata, TX/RX flag, completion work, completion skb queue, and back-pointer to `struct ath10k_usb`.
- `struct ath10k_usb` is the USB private object stored in `ar->drv_priv`; it contains a shared spinlock, USB device/interface pointers, pipe array, diagnostic buffers, and the parent `struct ath10k`.
- `struct ath10k_urb_context` connects a reusable URB context to its pipe, skb, and ath10k instance.
- `ath10k_usb_priv()` casts `ar->drv_priv` to the USB private type.

## Control Flow

This header does not execute logic directly, but it shapes the control flow in `usb.c`. Endpoint constants feed endpoint-to-pipe mapping, pipe IDs select TX/RX queues in HIF operations, and diagnostic structures are serialized through vendor control requests. `struct ath10k_usb_pipe` supports a lifecycle where URB contexts are allocated into `urb_list_head`, moved out for submission, returned by completions, and drained during cleanup.

## Dependencies

The header relies on Linux kernel types and macros made available by its includers: `struct list_head`, `struct usb_anchor`, `struct work_struct`, `struct sk_buff_head`, `struct usb_endpoint_descriptor`, `spinlock_t`, fixed-width integer types, little-endian annotations, `BIT()`, and packed attributes. It also references ath10k core types through forward usage of `struct ath10k` and the transport-private `struct ath10k_usb`.

## Integration Points

- `usb.c` is the direct consumer of every structure and constant in this header.
- The logical pipe IDs are the bridge between HTC service mapping and USB endpoint routing.
- Diagnostic command structs are consumed by the HIF `diag_read` and `diag_write` operations.
- `ath10k_usb_priv()` is the common accessor used by USB HIF, probe, cleanup, and PM paths to retrieve bus-private state from ath10k core state.

## Risks

- Endpoint addresses are hard-coded, so firmware or devices with different descriptors require code changes or additional mapping logic.
- `ATH10K_USB_PIPE_INVALID` is defined as `ATH10K_USB_PIPE_MAX`; call sites must avoid indexing with it.
- The header has no standalone include list for every type it uses; it assumes inclusion after kernel USB/skbuff/workqueue/list definitions through `usb.c`.
- `diag_cmd_buffer` and `diag_resp_buffer` in `struct ath10k_usb` imply single shared diagnostic command storage, so concurrent diagnostic operations would need external serialization.
- `struct ath10k_urb_context::ar` exists but the implementation primarily reaches `ar` through `pipe->ar_usb->ar`, so stale or unused fields could confuse future changes.

## Test/Build Signals

- Compile coverage should confirm all declared kernel types are visible from `usb.c` and any future includers.
- Endpoint mapping tests or instrumentation should verify each `ATH10K_USB_EP_ADDR_APP_*` maps to the intended `enum ath10k_usb_pipe_id`.
- Runtime debug logs from `usb.c` can confirm pipe allocation counts match `TX_URB_COUNT` and `RX_URB_COUNT` and that max packet sizes are populated from descriptors.
