# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/proto.h

## Purpose
`proto.h` defines the transport-agnostic protocol callback interface between brcmfmac common code and concrete firmware protocols such as BCDC and MSGBUF. It also provides inline wrappers used throughout the driver.

## Important APIs/Data Structures
- `enum proto_addr_mode` selects indirect or direct address mode.
- `struct brcmf_skb_reorder_data` reserves skb control-block space for RX reorder tracking.
- `struct brcmf_proto` is the main callback table: header parsing, dcmd query/set, queued/data TX, address mode, peer operations, RX reorder, interface lifecycle hooks, init completion, debugfs creation, and protocol-private data.
- Inline helpers dispatch through `drvr->proto`, with guards for optional interface lifecycle and init callbacks.

## Control Flow
Callers use wrappers such as `brcmf_proto_hdrpull()`, `brcmf_proto_query_dcmd()`, `brcmf_proto_txdata()`, and `brcmf_proto_rxreorder()`. `brcmf_proto_hdrpull()` normalizes a nullable `ifp` output pointer by using a temporary local pointer if needed. Optional hooks like `add_if`, `del_if`, `reset_if`, and `init_done` return early or success when not installed.

## Dependencies
The header depends on brcmfmac core types (`struct brcmf_pub`, `struct brcmf_if`), Linux `struct sk_buff`, Ethernet address length, and protocol implementations installed by `proto.c`.

## Integration Points
- Included by common core, bus, cfg80211, BCDC, and MSGBUF code that need protocol operations.
- `brcmf_proto_attach()` and `brcmf_proto_detach()` are the lifecycle entry points implemented in `proto.c`.
- `brcmf_proto_is_reorder_skb()` integrates protocol reorder metadata with RX processing.

## Risks
- Most wrappers assume `drvr->proto` and required callbacks are valid; incorrect attach ordering will crash.
- Callback signatures form an internal ABI between common code and protocol implementations.
- `brcmf_skb_reorder_data` overlays `skb->cb`, so it must not conflict with other control-block users in the same RX path.

## Test/Build Signals
Compilation validates all protocol implementations fill compatible callbacks. Runtime signals are successful control dcmds, TX/RX operation, interface lifecycle events, and debugfs creation after `brcmf_proto_attach()`.
