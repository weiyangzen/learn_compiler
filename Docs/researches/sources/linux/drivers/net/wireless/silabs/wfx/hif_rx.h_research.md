# Research: sources/linux/drivers/net/wireless/silabs/wfx/hif_rx.h

## Purpose
`hif_rx.h` declares the WFX HIF receive dispatcher.

## Important APIs/Data Structures
It forward-declares `struct wfx_dev` and `struct sk_buff`, then declares `void wfx_handle_rx(struct wfx_dev *wdev, struct sk_buff *skb)`.

## Control Flow
The bottom-half code calls this function after reading a complete HIF message from the bus. The implementation consumes or frees the SKB.

## Dependencies
It keeps dependencies minimal and leaves HIF details to the implementation.

## Integration Points
The header connects `bh.c` to `hif_rx.c`.

## Risks
SKB lifetime is implicit in the API; callers must not reuse the SKB after dispatch.

## Test/Build Signals
Signals include successful BH/RX compilation and runtime RX/confirmation dispatch without SKB leaks.
