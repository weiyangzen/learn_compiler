# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_gso.h

## Purpose
`bnxt_gso.h` declares software UDP GSO support and provides inline sizing helpers used by the transmit path to avoid exhausting descriptor and inline-header resources.

## Important APIs/Data Structures
- `BNXT_SW_USO_MAX_SEGS` limits the number of software UDP segmentation headers tracked in the inline header ring.
- `BNXT_SW_USO_MAX_DESCS` defines a conservative descriptor upper bound for one software-segmented UDP skb.
- `bnxt_inline_avail` returns the number of available inline header slots using a wrapping producer and last-completed value.
- `bnxt_min_tx_desc_cnt` returns a minimum TX descriptor reservation, choosing the larger software USO bound when the device lacks hardware UDP GSO support.
- `bnxt_sw_udp_gso_xmit` is declared as the software UDP GSO transmit function.

## Control Flow
- The header has only inline helper control flow. `bnxt_inline_avail` subtracts producer and completion counters in the bounded inline ring space.
- `bnxt_min_tx_desc_cnt` branches on `bp->dev->gso_partial_features & NETIF_F_GSO_UDP_L4` to decide whether normal `MAX_SKB_FRAGS + 1` accounting is sufficient or the larger software USO descriptor budget is required.

## Dependencies
- Depends on `struct bnxt`, `struct bnxt_tx_ring_info`, `struct netdev_queue`, and `struct sk_buff` definitions from the bnxt transmit path.
- Uses kernel feature flag `NETIF_F_GSO_UDP_L4`, `MAX_SKB_FRAGS`, and local ring fields.

## Integration Points
- Included by `bnxt_gso.c` and by transmit code that needs the minimum descriptor count before queueing packets.
- The inline availability helper is paired with completion-side updates to `tx_inline_cons`.

## Risks
- The max descriptor formula must stay synchronized with `bnxt_sw_udp_gso_xmit`; if the transmit routine emits more BDs than the header reserves, TX ring corruption is possible.
- Inline availability relies on power-of-two wrapping behavior from `BNXT_SW_USO_MAX_SEGS`; changing the constant requires checking mask arithmetic in the implementation.
- Capability detection must match hardware offload programming, or the driver may reserve too few descriptors for software UDP GSO.

## Test/Build Signals
- Build validation ensures the inline helpers see the expected bnxt TX ring fields.
- Runtime validation is indirect through UDP GSO traffic, TX queue stop/wake behavior, and absence of descriptor starvation when hardware UDP GSO is unavailable.
