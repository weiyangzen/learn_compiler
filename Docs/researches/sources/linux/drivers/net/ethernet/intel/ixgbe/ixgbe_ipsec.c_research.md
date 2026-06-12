# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_ipsec.c

## Purpose

This file implements ixgbe IPsec hardware offload support. It initializes and clears security engines, programs Tx and Rx security association tables, exposes XFRM device callbacks, translates trusted VF mailbox requests into PF-owned offload state, restores offloads after reset, and annotates Tx/Rx packets so the network stack and descriptors agree about IPsec crypto offload.

## Important APIs/Data Structures

- `aes_gcm_name` is fixed to `rfc4106(gcm(aes))`; `ixgbe_ipsec_parse_proto_keys()` only accepts that AEAD with 128-bit authentication and a 128-bit key plus optional 32-bit salt.
- Hardware programming helpers include `ixgbe_ipsec_set_tx_sa()`, `ixgbe_ipsec_set_rx_item()`, `ixgbe_ipsec_set_rx_sa()`, `ixgbe_ipsec_set_rx_ip()`, and `ixgbe_ipsec_clear_hw_tables()`.
- Engine lifecycle helpers include `ixgbe_ipsec_stop_data()`, `ixgbe_ipsec_stop_engine()`, `ixgbe_ipsec_start_engine()`, and public `ixgbe_ipsec_restore()`.
- XFRM integration is through `ixgbe_xfrmdev_ops`, with `.xdo_dev_state_add = ixgbe_ipsec_add_sa` and `.xdo_dev_state_delete = ixgbe_ipsec_del_sa`.
- VF integration is through public `ixgbe_ipsec_vf_add_sa()`, `ixgbe_ipsec_vf_del_sa()`, and `ixgbe_ipsec_vf_clear()`.
- Packet-path integration is through public `ixgbe_ipsec_tx()` and `ixgbe_ipsec_rx()`.
- Initialization/teardown are public `ixgbe_init_ipsec_offload()` and `ixgbe_stop_ipsec_offload()`.

## Control Flow

- `ixgbe_init_ipsec_offload()` skips 82598 hardware and devices whose security status registers report Tx or Rx offload disabled. Otherwise it allocates `struct ixgbe_ipsec`, Rx SA, Tx SA, and Rx IP tables, clears hardware state, and installs `netdev->xfrmdev_ops`.
- Adding an SA enters `ixgbe_ipsec_add_sa()`. It validates ESP/AH protocol, transport mode, no management-IP conflict, and crypto offload type. Inbound SAs allocate an Rx table index, parse keys, find or create a shared Rx IP table entry, program Rx IP and Rx SA hardware tables, assign an Rx offload handle, increment counts, and add the SA to the RCU hash. Outbound SAs validate SR-IOV bridge restrictions, allocate a Tx table index, parse keys, program the Tx SA hardware table, and assign a Tx offload handle.
- The first successful SA starts the security engine and sets `IXGBE_FLAG2_IPSEC_ENABLED`.
- Deleting an SA enters `ixgbe_ipsec_del_sa()`. It derives the hardware index from `xs->xso.offload_handle`, clears the hardware row, removes Rx SAs from the hash, decrements shared Rx IP-table refcounts, clears IP entries when the last referencing SA is removed, and stops the engine when both SA counts drop to zero.
- `ixgbe_ipsec_restore()` handles reset by stopping the engine, clearing hardware tables, restarting the engine, reprogramming non-VF SAs, deleting VF SAs, and restoring Rx IP address rows.
- VF add requests are accepted only from trusted VFs with VF IPsec enabled, and Tx offload is blocked. The PF builds a minimal `xfrm_state` and AEAD structure from `struct sa_mbx_msg`, calls `ixgbe_ipsec_add_sa()`, marks the resulting SA as VF-owned, and returns the PF offload handle in the mailbox buffer. VF delete validates ownership before calling the normal delete path and freeing the synthetic `xfrm_state`.
- `ixgbe_ipsec_tx()` reads the packet security path, finds the Tx SA from the XFRM offload handle, sets ixgbe Tx flags, fills ESP descriptor command bits, computes trailer length for non-GSO ESP packets, and enables encryption if the SA requires it.
- `ixgbe_ipsec_rx()` decodes descriptor packet type bits, locates IPv4 or IPv6 and AH or ESP headers, finds a matching Rx `xfrm_state` by SPI/address/protocol, attaches it to the skb secpath, marks crypto offload success, and increments the adapter Rx IPsec counter.

## Dependencies

- Includes `ixgbe.h`, `<net/xfrm.h>`, `<crypto/aead.h>`, and `<linux/if_bridge.h>`.
- Uses ixgbe hardware register access macros and register definitions such as `IXGBE_WRITE_REG`, `IXGBE_READ_REG`, `IXGBE_IPSTXKEY`, `IXGBE_IPSRXKEY`, `IXGBE_SECTXCTRL`, `IXGBE_SECRXCTRL`, `IXGBE_SECTXSTAT`, `IXGBE_SECRXSTAT`, `IXGBE_MANC`, management IP registers, and descriptor packet type bits.
- Uses data structures and constants declared in `ixgbe_ipsec.h`: SA table sizes, mode bits, base offload-handle indices, `struct rx_sa`, `struct rx_ip_sa`, `struct tx_sa`, `struct ixgbe_ipsec`, `struct ixgbe_ipsec_tx_data`, and `struct sa_mbx_msg`.
- Depends on XFRM stack helpers including `xfrm_state_hold()`, `xfrm_input_state()`, `xfrm_offload()`, `secpath_set()`, `xfrm_aead_get_byname()`, and `xfrmdev_ops`.
- Uses RCU hash-table operations for inbound SA lookup and removal.

## Integration Points

- The netdevice advertises crypto offload by assigning `adapter->netdev->xfrmdev_ops`.
- The Tx path calls `ixgbe_ipsec_tx()` before building context descriptors so IPsec command bits, SA index, and trailer length can be folded into descriptor programming.
- The Rx path calls `ixgbe_ipsec_rx()` after hardware classification so successful hardware crypto can be reflected into skb XFRM metadata.
- PF/VF mailbox handling can call `ixgbe_ipsec_vf_add_sa()`, `ixgbe_ipsec_vf_del_sa()`, and `ixgbe_ipsec_vf_clear()` for trusted VF offloads.
- Reset handling calls `ixgbe_ipsec_restore()` to rebuild hardware security tables from software state.

## Risks

- Hardware table writes require exact endian handling. Keys are written in reversed word order with big-endian conversion, while SPI and IP address registers use different conversions.
- `ixgbe_ipsec_rx()` assumes no VLAN header sits between Ethernet and IP because such packets are not recognized for this offload path.
- The inbound IP table is shared by reference count. Bugs in add/delete refcounting can leave stale destination addresses or clear entries still needed by another SA.
- VF SAs are intentionally removed during PF reset restore because VF state is expected to be replayed or gone; callers must not expect VF offloads to persist across PF reset.
- The VF add path allocates a synthetic `xfrm_state`; delete frees only `xs` directly after `ixgbe_ipsec_del_sa()`, while the add-error path separately frees `xs->aead`, so ownership assumptions are delicate.
- Management IP filters are checked to avoid conflicts with BMC/manageability traffic; missing a register case could allow IPsec offload to intercept management-bound packets.
- When MSI, queue, or reset paths call into IPsec, `adapter->ipsec` must remain valid; `ixgbe_stop_ipsec_offload()` clears the pointer before freeing tables.

## Test/Build Signals

- Build signal: requires XFRM device offload, crypto AEAD declarations, bridge mode constants, RCU hash helpers, and ixgbe IPsec register definitions.
- Initialization signal: `ixgbe_init_ipsec_offload()` should leave `netdev->xfrmdev_ops` populated only when hardware security offload is available.
- XFRM negative tests should return extack messages for unsupported protocol, non-transport mode, management-IP conflict, unsupported offload type, compression, missing SA table space, and unsupported AEAD parameters.
- Packet-path signal: outbound ESP offload should set `IXGBE_TX_FLAGS_IPSEC`, `IXGBE_TX_FLAGS_CC`, descriptor IPsec type bits, optional IPv4 bit, encryption bit, and non-GSO trailer length.
- Receive signal: hardware-classified AH/ESP packets with a matching Rx SA should gain a secpath entry and `CRYPTO_SUCCESS`, and `adapter->rx_ipsec` should increment.
- Reset signal: after `ixgbe_ipsec_restore()`, non-VF software SAs should be present in hardware tables again and VF-owned entries should be removed.
