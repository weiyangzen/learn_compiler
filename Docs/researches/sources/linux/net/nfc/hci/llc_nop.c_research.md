# Research: sources/linux/net/nfc/hci/llc_nop.c

## Purpose

`llc_nop.c` implements the passthrough NFC HCI LLC engine. It adds no framing, connection state, or retransmission; it forwards HCI sk_buffs directly between the HCI core and the lower driver.

## Important APIs and Data Structures

- `struct llc_nop` stores the HCI device pointer, lower transmit callback, upper receive callback, headroom/tailroom values, and failure callback.
- Engine callbacks: `llc_nop_init()`, `llc_nop_deinit()`, `llc_nop_start()`, `llc_nop_stop()`, `llc_nop_rcv_from_drv()`, and `llc_nop_xmit_from_hci()`.
- `llc_nop_ops` is registered by `nfc_llc_nop_register()`.

## Control Flow

Initialization sets receive headroom and tailroom to zero, allocates engine state, and records callbacks. Start and stop are no-ops that return success. Receive from the driver immediately invokes `rcv_to_hci`; transmit from HCI immediately invokes `xmit_to_drv`.

## Dependencies

The file depends on local `llc.h`, Linux allocation helpers, HCI callback types, and the public `LLC_NOP_NAME` constant through the included headers.

## Integration Points

The LLC manager registers this engine during `nfc_llc_init()`. HCI devices that choose the nop link layer get direct frame forwarding through this engine.

## Risks

There is no flow control, recovery, or error handling beyond returning the lower transmit result. The stored failure callback is unused. Drivers using this engine must already provide a reliable framing/link layer compatible with HCI packet boundaries.

## Test and Build Signals

Signals include successful registration under `LLC_NOP_NAME`, device allocation with zero LLC receive overhead, direct receive delivery to HCI, direct transmit delivery to the driver, and clean deinit freeing the private state.
