# Research: sources/linux/net/bridge/netfilter/nft_meta_bridge.c

## Purpose
This file implements bridge-family nftables `meta` expression extensions for bridge-specific keys. It reads bridge in/out interface names, ingress PVID, ingress VLAN protocol, bridge hardware address, and sets the bridge broute flag.

## Important APIs/data structures
The module registers `struct nft_expr_type nft_meta_bridge_type` for family `NFPROTO_BRIDGE`. It uses `struct nft_meta` private data and expression ops for get and set paths. Bridge-specific keys include `NFT_META_BRI_IIFNAME`, `NFT_META_BRI_OIFNAME`, `NFT_META_BRI_IIFPVID`, `NFT_META_BRI_IIFVPROTO`, `NFT_META_BRI_IIFHWADDR`, and `NFT_META_BRI_BROUTE`.

## Control flow
Expression selection chooses get ops when a destination register is supplied and set ops when a source register is supplied. Get evaluation resolves the master bridge for input or output bridge ports, reads names, PVID, VLAN protocol, or bridge MAC address, and falls back to generic nft meta handling for other keys. Set evaluation currently handles `NFT_META_BRI_BROUTE` by updating `BR_INPUT_SKB_CB(skb)->br_netfilter_broute`. Validation restricts broute and ingress hardware-address use to prerouting where bridge input context is valid.

## Dependencies
It depends on nftables core meta helpers, bridge private VLAN APIs, bridge port/master lookup, netfilter bridge hook constants, and UAPI bridge nft meta keys.

## Integration points
It is built by `CONFIG_NFT_BRIDGE_META` and exposes bridge-specific nftables `meta` behavior in the bridge family. It interoperates with bridge VLAN state in `br_vlan.c` and broute handling used by bridge input.

## Risks
PVID and VLAN protocol reads require the ingress device to be a bridge port and VLAN filtering to be enabled; otherwise evaluation breaks. Hook validation must prevent setting broute outside prerouting. Generic meta fallback must remain compatible with common nft meta semantics.

## Test/build signals
Build with `CONFIG_NFT_BRIDGE_META`. Runtime checks should evaluate bridge iif/oif names, ingress PVID/protocol with VLAN filtering enabled and disabled, bridge hardware address, broute set expressions in prerouting, invalid hooks, and generic meta fallback keys.
