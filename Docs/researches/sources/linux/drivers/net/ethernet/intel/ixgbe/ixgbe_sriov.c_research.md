# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_sriov.c

## Purpose
`ixgbe_sriov.c` implements SR-IOV PF-side management for ixgbe. It enables and disables VFs, manages per-VF state, dispatches VF mailbox requests, resets VF hardware state, programs VF MAC/VLAN/multicast filters, controls VF queues and link state, handles VF rate limiting, exposes netdev VF administration hooks, and recovers from malicious-driver-detection events.

## Important APIs and Data Structures
- SR-IOV lifecycle APIs include `ixgbe_enable_sriov`, `ixgbe_disable_sriov`, and `ixgbe_pci_sriov_configure`.
- Per-VF state is held in `adapter->vfinfo`, with fields for MAC address, PF-set MAC/VLAN/QoS, spoof checking, trust, API revision, clear-to-send state, link state, RSS query permission, multicast hashes, and rate limit.
- Mailbox dispatch centers on `ixgbe_msg_task`, `ixgbe_rcv_msg_from_vf`, `ixgbe_vf_reset_msg`, `ixgbe_rcv_ack_from_vf`, `ixgbe_ping_vf`, and `ixgbe_ping_all_vfs`.
- VF resource helpers include `ixgbe_alloc_vf_macvlans`, `ixgbe_set_vf_mac`, `ixgbe_set_vf_vlan`, `ixgbe_set_vf_multicasts`, `ixgbe_restore_vf_multicasts`, `ixgbe_set_vf_macvlan`, `ixgbe_clear_vf_vlans`, and `ixgbe_write_qde`.
- Netdev administration hooks include `ixgbe_ndo_set_vf_mac`, `ixgbe_ndo_set_vf_vlan`, `ixgbe_ndo_set_vf_bw`, `ixgbe_ndo_set_vf_spoofchk`, `ixgbe_ndo_set_vf_rss_query_en`, `ixgbe_ndo_set_vf_trust`, `ixgbe_ndo_set_vf_link_state`, and `ixgbe_ndo_get_vf_config`.
- Security and recovery APIs include `ixgbe_check_mdd_event`, spoofing configuration, trust-gated xcast mode, and VF reset/ping flows.

## Control Flow
SR-IOV enable rejects active XDP, sets SR-IOV and VMDq flags, allocates `vfinfo`, initializes VF defaults, configures bridge mode, adjusts traffic classes based on VF count, disables RSC, optionally enables PCI SR-IOV, resets the adapter, and captures VF PCI device references. Disable first sets `num_vfs` to zero under `vfs_lock`, releases VF device refs, frees state, disables MDD, conditionally disables PCI SR-IOV if VFs are not assigned, clears feature flags when possible, restores RSS/VMDq limits, and waits briefly for transactions to settle.

`ixgbe_msg_task` checks MDD, locks `vfs_lock`, then for each VF handles reset, request, and ACK bits through the mailbox helpers from `ixgbe_mbx.c`. A reset message clears filters and mailbox memory, restores PF-assigned VLAN/MAC policy, resets multicast and IPsec state, toggles VF queue registers, enables CTS, configures spoof counting, clears TDWBA registers, and replies with ACK or NACK plus the VF MAC. Non-reset mailbox commands are rejected until `clear_to_send` is true, then dispatched by opcode for MAC, multicast, VLAN, LPE, MACVLAN, API negotiation, queue info, RSS data, xcast mode, link state, IPsec, PF link status, or feature negotiation. The reply is ACK/NACK plus CTS.

Netdev hooks validate VF indices and policy, then update hardware state and `vfinfo`. PF-assigned MAC or VLAN settings restrict what the VF can override unless trusted. Link-state changes toggle VF Tx/Rx enables and ping the VF so it rebuilds. Rate limiting is allowed only on 10G link with zero minimum rate.

## Dependencies
This file depends on `ixgbe.h`, `ixgbe_type.h`, `ixgbe_mbx.h`, and `ixgbe_sriov.h`, plus Linux PCI SR-IOV, netdevice, VLAN, bridge, IP/TCP/IPv6, and allocation APIs. It calls many driver helpers outside this file, including adapter reinit, MAC filter sync, VLAN promisc updates, receive mode programming, IPsec VF operations, RSS table/key storage, and MAC operation callbacks.

## Integration Points
The PCI SR-IOV sysfs configure callback reaches `ixgbe_pci_sriov_configure`. The service task or interrupt bottom half reaches `ixgbe_msg_task`. Netlink VF configuration reaches the `ndo_set_vf_*` and `ndo_get_vf_config` hooks. Mailbox constants from `ixgbe_mbx.h` define the VF ABI. Hardware reset and link-change paths call VF reset, ping, and rate-limit helpers.

## Risks
- `num_vfs` and `vfinfo` lifetime require careful locking; code paths outside `vfs_lock` must not dereference freed VF state.
- Mailbox ABI behavior depends on API revision gating; allowing a command for the wrong version can break older VFs.
- PF-set MAC/VLAN and trust policy are security-sensitive because they control spoofing, promiscuous modes, and VF filter access.
- Assigned VFs prevent full SR-IOV disable; callers must handle `-EPERM` without assuming hardware resources were deallocated.
- Rate limiting depends on current link speed; speed changes clear VF limits.
- VLAN table cleanup touches shared PF/VF VLVF and VFTA resources and can affect PF visibility if mishandled.

## Test and Build Signals
Build signals require `CONFIG_PCI_IOV` and netdev VF ops. Runtime tests should cover creating and removing VFs via PCI sysfs, loading VF drivers, VF reset mailbox ACK/NACK, PF-set MAC/VLAN enforcement, trusted and untrusted xcast changes, RSS query enablement, spoof checking toggles, link-state disable/auto, rate-limit programming at 10G, MDD event recovery, and unload behavior with assigned VFs.
