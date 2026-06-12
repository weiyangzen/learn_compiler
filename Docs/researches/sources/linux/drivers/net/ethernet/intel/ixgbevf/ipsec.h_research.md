# Research: sources/linux/drivers/net/ethernet/intel/ixgbevf/ipsec.h

## Purpose
This header defines the VF IPsec offload data model shared by `ixgbevf` IPsec code and the main VF data path. It provides SA table sizing, offload-handle bases, Rx mode bits, software SA records, Tx context data, and the mailbox message payload sent to the PF.

## Important APIs/Data Structures
- `IXGBE_IPSEC_MAX_SA_COUNT` sets 1024 Rx SAs and 1024 Tx SAs, split by `IXGBE_IPSEC_BASE_RX_INDEX` and `IXGBE_IPSEC_BASE_TX_INDEX`.
- `IXGBE_IPSEC_AUTH_BITS` fixes the supported authentication size at 128 bits.
- `struct rx_sa` stores an inbound XFRM state pointer, destination IP address, key, salt, mode bits, PF SA handle, hash node, and use/decrypt flags.
- `struct tx_sa` stores an outbound XFRM state pointer, key, salt, PF SA handle, and encrypt/use flags.
- `struct ixgbevf_ipsec_tx_data` carries per-packet descriptor metadata: flags, ESP trailer length, and PF SA index.
- `struct ixgbevf_ipsec` owns the Rx/Tx SA tables, counts, and an RCU hash table for inbound lookup by SPI.
- `struct sa_mbx_msg` is the VF-to-PF programming payload containing SPI, direction, protocol, family, destination address, and AEAD key material.

## Control Flow
There is no executable control flow. `ipsec.c` allocates and populates these structures during XFRM state add/delete, Rx lookup, Tx descriptor preparation, and reset restore.

## Dependencies
- Uses kernel hash-list and hash-table declarations through included headers in translation units that include this file.
- References `struct xfrm_state` from the XFRM subsystem and endian types such as `__be32`.
- Included by `ixgbevf.h`, which means these type definitions are visible to the wider VF driver when IPsec prototypes are enabled.

## Integration Points
- `ixgbevf_adapter` stores `struct ixgbevf_ipsec *ipsec` under XFRM-related configuration.
- Tx paths pass `struct ixgbevf_ipsec_tx_data` to descriptor-building code after `ixgbevf_ipsec_tx()` fills it.
- Rx paths call `ixgbevf_ipsec_rx()` with descriptor packet-type information and use the SA hash/table state defined here.
- PF mailbox handling must decode `struct sa_mbx_msg` consistently with this layout.

## Risks
- SA table size and offload-handle base constants must remain synchronized with the PF and with handle arithmetic in `ipsec.c`.
- `struct sa_mbx_msg` is a mailbox ABI. Field order, sizes, and endian expectations cannot change without a matching PF-side change.
- Storing raw `struct xfrm_state *` pointers requires correct XFRM lifetime management in the implementation.
- Fixed key and salt arrays encode the driver’s narrow AES-GCM support; broader algorithm support would require ABI and table changes.

## Test/Build Signals
- Builds with IPsec enabled validate that all declarations match the implementation and descriptor code.
- Functional signals include successful SA add/delete through XFRM, correct PF mailbox decoding, correct Tx context generation, inbound SA hash lookup, and reset restore using the saved tables.
