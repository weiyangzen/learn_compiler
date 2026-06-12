# Research: sources/linux/include/net/libeth/tx.h

## Purpose
This header defines libeth transmit-completion metadata and helpers. It abstracts completion of skb, slab, fragment, XDP, and XSK send queue elements so drivers can unmap/free buffers and update NAPI-local statistics consistently.

## Important APIs and Data Structures
`enum libeth_sqe_type` classifies send queue elements: empty/context, slab buffer, skb fragment, skb, XDP_TX shared info, XDP xmit frame, XDP xmit fragment, XSK TX buffer, and XSK TX fragment. `struct libeth_sqe` stores the type, batch completion index, union of backing object pointers, DMA address/length, fragment count, packet/byte counts, and driver-private scratch field. `LIBETH_SQE_CHECK_PRIV()` validates that a private value fits in `sqe->priv`.

`struct libeth_cq_pp` carries completion context: DMA device, XDP frame bulk, skb or XDP stats pointer, XDP TX count, and NAPI-context flag. `libeth_tx_complete()` handles common skb/slab/frag completions inline, and `libeth_tx_complete_any()` handles the full type set.

## Control Flow
Drivers fill an SQE when mapping a buffer for transmit. On completion, they pass the SQE and completion parameters to `libeth_tx_complete()` or `libeth_tx_complete_any()`. The helper unmaps DMA for skb/frag/slab types, consumes skbs in NAPI-aware mode, frees slab buffers, updates packet/byte stats for skb completions, and marks the SQE empty.

## Dependencies
The header depends on sk_buff, DMA unmap helpers embedded in structures, XDP frame bulk handling, libeth stats types, NAPI skb consumption, and device DMA APIs.

## Integration Points
libeth Ethernet drivers use this from completion queue poll paths for normal skb TX, XDP TX, XDP ndo_xdp_xmit, and XSK transmit completions. It pairs with stats structures from `libeth/types.h` and queue-specific driver private fields.

## Risks
The inline helper only fully handles a subset of types; drivers using XDP/XSK-specific SQEs must call `libeth_tx_complete_any()` when needed. DMA direction and length must match the original mapping. Stats pointers in `libeth_cq_pp` must match the queue type. Reusing an SQE before it is marked empty can leak DMA mappings or double-free buffers.

## Test and Build Signals
Signals include TX completion for skb, fragments, and slab buffers, XDP/XSK completion paths through `libeth_tx_complete_any()`, DMA unmap validation, NAPI versus non-NAPI skb consumption, packet/byte stats updates, and private scratch size assertions.
