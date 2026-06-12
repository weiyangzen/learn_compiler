# Research: sources/linux/drivers/net/ethernet/intel/ixgbevf/ipsec.c

## Purpose
This file implements VF IPsec/XFRM crypto offload support for `ixgbevf`. It tracks software security associations, asks the PF to program or delete hardware SAs through mailbox messages, advertises ESP offload features, restores SAs after reset, prepares Tx descriptor metadata, and annotates received packets whose IPsec processing completed in hardware.

## Important APIs/Data Structures
- `ixgbevf_xfrmdev_ops` wires XFRM state add/delete callbacks to `ixgbevf_ipsec_add_sa()` and `ixgbevf_ipsec_del_sa()`.
- `ixgbevf_ipsec_set_pf_sa()` and `ixgbevf_ipsec_del_pf_sa()` serialize mailbox requests with `adapter->mbx_lock` and exchange `IXGBE_VF_IPSEC_ADD`/`IXGBE_VF_IPSEC_DEL` messages with the PF.
- `ixgbevf_ipsec_restore()` replays used Rx and Tx SAs after reset when `NETIF_F_HW_ESP` is enabled.
- `ixgbevf_ipsec_tx()` validates the outbound XFRM state, maps the offload handle to a Tx SA, sets `IXGBE_TX_FLAGS_IPSEC`, fills `ixgbevf_ipsec_tx_data`, and derives ESP trailer length for non-GSO packets.
- `ixgbevf_ipsec_rx()` decodes descriptor packet-type bits, locates IPv4/IPv6 and AH/ESP headers, finds the matching Rx SA, attaches a secpath, marks `xfrm_offload` as `CRYPTO_DONE`/`CRYPTO_SUCCESS`, and increments `rx_ipsec`.
- `ixgbevf_init_ipsec_offload()` allocates SA tables/hash state, installs XFRM ops, and enables ESP/GSO feature bits. `ixgbevf_stop_ipsec_offload()` frees those tables.

## Control Flow
IPsec initialization first checks mailbox API and PF feature support, allocates the top-level `ixgbevf_ipsec`, Rx SA table, Tx SA table, and hash table, then exposes XFRM operations and netdev hardware ESP features.

When XFRM adds an SA, the driver validates PF support, AH/ESP protocol, transport mode, and crypto offload type. Inbound SAs reject compression, find an empty Rx slot, parse the AES-GCM key/salt, derive mode bits from protocol/decrypt/family, ask the PF to program the SA, save the PF SA handle, set the XFRM offload handle, count the SA, and hash it by SPI. Outbound SAs follow the same pattern with the Tx table and encryption flag.

Deletion maps the XFRM offload handle back to the Rx or Tx table, verifies the entry is in use, sends a PF delete request for the saved PF SA handle, removes inbound hash state if needed, clears the table entry, and decrements the count.

The Tx data path uses the XFRM state attached to the skb to fetch the Tx SA and produce context data for later descriptor construction. The Rx data path trusts hardware packet-type classification to find IPsec packets, matches them to an Rx SA, and marks the skb as successfully offloaded for the XFRM stack.

## Dependencies
- Includes `ixgbevf.h`, `<net/xfrm.h>`, and `<crypto/aead.h>`.
- Depends on `ipsec.h` for SA tables, mailbox message layout, offload handle bases, Rx mode bits, and Tx context data.
- Uses mailbox helpers declared in `ixgbevf.h`, feature bits in `adapter->pf_features`, descriptor packet-type constants from `defines.h`, and XFRM/secpath APIs.

## Integration Points
- Built only when `CONFIG_IXGBEVF_IPSEC` adds `ipsec.o` in the Makefile and enables real prototypes in `ixgbevf.h`.
- The main driver calls IPsec init/stop/restore from device lifecycle paths and calls Tx/Rx helpers from descriptor processing paths.
- The PF driver must understand the VF IPsec mailbox messages and return PF SA indices.
- `ethtool.c` exposes `tx_ipsec` and `rx_ipsec` counters from the adapter.

## Risks
- PF/VF mailbox protocol mismatches can leave software SA tables believing an SA exists when PF programming failed or returned an unexpected handle.
- Only `rfc4106(gcm(aes))` with the expected authentication length is accepted; other XFRM algorithms fail early.
- Rx SA matching is keyed by SPI, destination address, protocol, and address family. Incorrect packet parsing or VLAN assumptions can prevent valid offload completion marking.
- Offload handles are arithmetic offsets into fixed-size Rx/Tx tables; stale or corrupted handles can index the wrong SA if not caught.
- `ixgbevf_stop_ipsec_offload()` frees tables without explicitly deleting PF SAs; lifecycle callers must ensure reset/remove ordering clears hardware/PF state as intended.

## Test/Build Signals
- Build with `CONFIG_IXGBEVF_IPSEC=y/m` and `CONFIG_XFRM` coverage should verify xfrmdev callback prototypes, mailbox symbols, and descriptor constants.
- Runtime validation should add/delete inbound and outbound ESP transport-mode SAs, reject unsupported modes/algorithms, transmit ESP with and without GSO, receive hardware-classified ESP/AH packets, and reset the VF to confirm SA restore behavior.
- Negative tests should cover PF feature absent, full SA tables, mailbox failures, invalid offload handles, and packets with no matching Rx SA.
