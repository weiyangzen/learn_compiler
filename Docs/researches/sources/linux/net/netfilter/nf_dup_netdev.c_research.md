# Research: sources/linux/net/netfilter/nf_dup_netdev.c

## Purpose
This file implements nftables netdev packet forwarding and duplication helpers for egress transmission, plus flow offload action construction for fwd/dup netdev operations.

## Important APIs/Data Structures
- `nf_do_netdev_egress()` prepares and transmits an skb through a target `net_device`.
- `nf_fwd_netdev_egress()` forwards the original skb to an output interface.
- `nf_dup_netdev_egress()` clones the skb and transmits the clone.
- `nft_fwd_dup_netdev_offload()` adds a flow action entry with target device.
- The recursion counter from `nf_get_nf_dup_skb_recursion()` enforces `NF_RECURSION_LIMIT`.

## Control Flow
The common egress function drops packets that exceed recursion limit. For ingress-origin hooks with a valid MAC header, it ensures headroom, pushes the MAC header back, assigns the output device, clears timestamp, increments recursion, calls `dev_queue_xmit()`, and decrements recursion.

Forwarding resolves the device by interface index under RCU and consumes the original skb, freeing it if the device is missing. Duplication resolves the device and clones the skb with `GFP_ATOMIC`; only the clone is transmitted, leaving the original packet path untouched. Offload takes a device reference and stores it in the next flow action entry; destroy code releases that reference.

## Dependencies
Dependencies include nftables packet info/offload APIs, netdevice lookup/transmit, skb cloning/headroom helpers, netfilter netdev hook metadata, and flow action IDs.

## Integration Points
The exported functions are used by nftables fwd and dup expressions in the netdev family. Offload integrates those expressions with flow rule hardware/software offload.

## Risks
Forwarding consumes the original skb, while duplication does not; callers must choose the correct helper. Missing devices free forwarded skbs but silently skip duplication. MAC header push can fail if headroom cannot be made writable. Recursion accounting must remain balanced around transmit.

## Test/Build Signals
Tests should cover ingress and egress hook behavior, forwarding versus duplication skb ownership, missing output interfaces, clone allocation failure, recursion limit drops, MAC header preservation on ingress, and offload action creation/device reference release.
