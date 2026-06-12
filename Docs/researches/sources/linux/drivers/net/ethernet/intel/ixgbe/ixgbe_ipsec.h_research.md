# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_ipsec.h

## Purpose

This header defines ixgbe IPsec offload limits, hardware table selector bits, SA bookkeeping structures, per-packet Tx metadata, and the VF mailbox SA message layout used by the IPsec implementation.

## Important APIs/Data Structures

- `IXGBE_IPSEC_MAX_SA_COUNT` sets both Rx and Tx SA table capacity to 1024 entries.
- `IXGBE_IPSEC_MAX_RX_IP_COUNT` sets the separate inbound destination-IP table capacity to 128 entries.
- `IXGBE_IPSEC_BASE_RX_INDEX` and `IXGBE_IPSEC_BASE_TX_INDEX` partition XFRM offload handles so Rx handles start at 0 and Tx handles start at 1024.
- Register/index bits include `IXGBE_RXTXIDX_IPS_EN`, `IXGBE_RXIDX_TBL_SHIFT`, `IXGBE_RXTXIDX_IDX_SHIFT`, `IXGBE_RXTXIDX_READ`, and `IXGBE_RXTXIDX_WRITE`.
- `enum ixgbe_ipsec_tbl_sel` selects the Rx IP, SPI, or key table for a hardware write.
- Rx mode bits include `IXGBE_RXMOD_VALID`, `IXGBE_RXMOD_PROTO_ESP`, `IXGBE_RXMOD_DECRYPT`, `IXGBE_RXMOD_IPV6`, and shared `IXGBE_RXTXMOD_VF`.
- `struct rx_sa` stores inbound SA state, including hash linkage, XFRM state pointer, destination IP, key, salt, hardware mode, Rx IP table index, ownership flags, and VF id.
- `struct rx_ip_sa` stores a shared inbound destination IP row with reference count.
- `struct tx_sa` stores outbound SA state, key, salt, mode, encryption flag, and VF ownership.
- `struct ixgbe_ipsec_tx_data` carries descriptor-building flags, trailer length, and SA index for a Tx packet.
- `struct ixgbe_ipsec` is the driver IPsec context containing SA counts, allocated tables, and the inbound SA hash.
- `struct sa_mbx_msg` is the mailbox format for VF SA requests: SPI, direction, protocol, address family, address, and key material.

## Control Flow

There is no executable control flow in this header. Runtime behavior follows the layout: initialization allocates the tables in `struct ixgbe_ipsec`, XFRM add/delete paths fill or clear `rx_sa` and `tx_sa` rows, Rx lookup uses `rx_sa_list`, shared destination addresses use `rx_ip_sa.ref_cnt`, and the packet Tx path consumes `ixgbe_ipsec_tx_data` to build descriptors.

## Dependencies

- Uses kernel networking and crypto-facing types supplied by including code: `struct hlist_node`, `DECLARE_HASHTABLE`, `struct xfrm_state`, `__be32`, integer typedefs, and boolean types.
- The bit definitions are coupled to ixgbe IPsec hardware register formats used by the C implementation.
- VF mailbox layout depends on PF/VF control-plane code agreeing on `struct sa_mbx_msg`.

## Integration Points

- `ixgbe_ipsec.c` consumes all structures and constants in this header.
- The Tx descriptor path can use `struct ixgbe_ipsec_tx_data` without needing the full private SA table layout.
- PF/VF mailbox handlers can cast mailbox payloads to `struct sa_mbx_msg` for trusted VF SA add requests.
- XFRM offload handles use the Rx/Tx base index definitions to translate between XFRM state and ixgbe hardware SA table rows.

## Risks

- The offload-handle partition assumes Tx base equals the maximum Rx SA count. Changing table sizes requires auditing all handle arithmetic.
- `struct sa_mbx_msg` is a binary mailbox ABI; field size, endian, or ordering changes would break VF/PF communication.
- `struct rx_sa` contains both RCU hash linkage and direct table ownership flags. Deletion must keep the hash, table row, XFRM pointer, and IP-table refcount synchronized.
- The Rx IP table has fewer rows than the Rx SA table, so many unique destination addresses can exhaust IP rows before SA rows.

## Test/Build Signals

- Build signal: files including this header need declarations for XFRM, hash table, big-endian integer, and kernel boolean/list types.
- Capacity signal: attempts to add more than 1024 Rx or Tx SAs, or more than 128 distinct inbound destination IPs, should fail cleanly.
- ABI signal: VF add/delete mailbox tests should confirm `struct sa_mbx_msg` fields produce the expected PF offload handle and ownership marking.
