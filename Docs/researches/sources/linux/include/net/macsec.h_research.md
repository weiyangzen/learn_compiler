# Research: sources/linux/include/net/macsec.h

## Purpose
This header defines the in-kernel MACsec offload and security entity model. It provides constants for SCI/TCI/PN formats, key and association data structures, per-CPU statistics, and driver operations used to synchronize MACsec state with hardware.

## Important APIs and Data Structures
Important types include `sci_t`, `ssci_t`, `salt_t`, and `pn_t`; `struct macsec_key`; RX/TX SA and SC structures (`macsec_rx_sa`, `macsec_rx_sc`, `macsec_tx_sa`, `macsec_tx_sc`); `struct macsec_secy`, which holds validation, replay, encoding, cipher, offload, and active TX association state; `struct macsec_context`, which describes add/update/delete operations; and `struct macsec_ops`, the offload callbacks for devices. Statistics are split across RX/TX SA/SC and device counters with per-CPU wrappers.

## Control Flow
MACsec control code updates a `macsec_secy` and invokes `macsec_ops` callbacks with a `macsec_context` for device, secy, RXSC, RXSA, and TXSA changes. Packet paths use SCI, TCI, AN, PN, and ICV constants to encode or decode SecTAG state. `macsec_pn_wrapped()` reports PN exhaustion, and helpers expose whether SCI should be sent and how to access MACsec private/offload state for a netdev.

## Dependencies
The header depends on networking core types (`net_device`, `sk_buff` users), per-CPU counters, RCU/refcount conventions, crypto algorithm identifiers, and uapi MACsec definitions. Offload callbacks depend on lower devices and `metadata_dst` for hardware integration.

## Integration Points
MACsec virtual devices, lower NIC drivers, ethtool/stat paths, and rtnetlink configuration all meet at this contract. Offload-capable drivers implement `macsec_ops`; the software MACsec layer owns secy/SA/SC state and asks hardware to mirror it.

## Risks
Packet number wrap, replay-window handling, XPN salt/SSCI layout, and RCU lifetime of SAs are correctness-sensitive. Offload drivers must preserve the exact MACsec state model, including active association numbers and validation modes, or encrypted traffic may be accepted, dropped, or leaked incorrectly.

## Test and Build Signals
Build signals include MACsec core and offload driver builds with this header. Runtime signals include successful offload add/update/delete operations, monotonically updated PN counters, correct replay/drop stats, and fallback behavior when `macsec_netdev_is_offloaded()` is false.
