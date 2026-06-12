# Research: sources/linux/drivers/net/ethernet/cisco/enic/enic_res.h

## Purpose
This header is the ENIC resource contract shared by transmit, receive, and device setup code. It defines ENIC ring/MTU limits, feature flag helpers, descriptor posting wrappers, and prototypes for firmware/resource management.

## Important APIs/Data Structures
- Constants include `ENIC_MIN_WQ_DESCS`, `ENIC_MAX_WQ_DESCS`, `ENIC_MIN_RQ_DESCS`, `ENIC_MAX_RQ_DESCS`, `ENIC_MAX_MTU`, and filter limits.
- `ENIC_SETTING(enic, f)` maps firmware `VENETF_*` flags into boolean driver decisions.
- Inline posting helpers: `enic_queue_wq_desc_ex()`, `enic_queue_wq_desc_cont()`, checksum, L4 checksum, TSO, and `enic_queue_rq_desc()`.
- Function declarations expose resource, VLAN, RSS, and NIC configuration operations.

## Control Flow
Transmit callers choose a wrapper based on offload mode, which encodes a `wq_enet_desc` and advances the vNIC WQ software ring through `vnic_wq_post()`. Receive buffer refill encodes an `rq_enet_desc` and advances the RQ through `vnic_rq_post()`.

## Dependencies
Includes Ethernet WQ/RQ descriptor headers and generic `vnic_wq.h`/`vnic_rq.h`. It assumes `VNIC_PADDR_TARGET` from the vNIC device layer and `VENETF_*` feature bits from `vnic_enet.h` via including users.

## Integration Points
Used by ENIC TX and RX paths as the common descriptor emission layer, and by probe/open paths for resource management declarations. It is the narrow point where SKB/page DMA addresses become hardware descriptors.

## Risks
Inline wrappers hide critical descriptor flags; incorrect SOP/EOP/CQ-entry/offload arguments can leak SKBs, miss completions, or produce bad hardware checksum behavior. Length fields are truncated to descriptor masks, so callers must validate sizes before posting.

## Test/Build Signals
Compile-time checking comes from all ENIC objects including this header. Runtime validation is indirect through successful TX/RX completions, queue accounting, and offload behavior.
