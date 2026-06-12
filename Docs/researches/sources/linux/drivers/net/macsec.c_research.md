# Research: sources/linux/drivers/net/macsec.c

## Purpose

`macsec.c` implements the IEEE 802.1AE MACsec virtual netdevice. It creates SecY devices over Ethernet lower devices, encrypts/protects outbound frames with AES-GCM when software mode is used, validates/decrypts inbound MACsec frames, manages secure channels and secure associations through generic netlink, and supports MAC/PHY hardware offload integration.

## Important APIs/data structures

- Device private state: `struct macsec_dev` contains `struct macsec_secy`, the lower `real_dev`, per-CPU SecY stats, a list node for all SecYs on the same lower device, GRO cells, offload mode, and TX tag state.
- Lower-device RX state: `struct macsec_rxh_data` stores the list of MACsec SecYs registered on a real device.
- Wire headers and IVs: `struct macsec_eth_header`, `struct gcm_iv`, and `struct gcm_iv_xpn`.
- Crypto callback state: `struct macsec_cb` fits in `skb->cb` and carries AEAD request, SA pointer, association number, validation result, and SCI presence.
- SA/SC helpers: `macsec_rxsa_get/put()`, `macsec_txsa_get/put()`, `create_rx_sc()`, `del_rx_sc()`, `init_rx_sa()`, and `init_tx_sa()`.
- Rtnetlink ops: `macsec_link_ops` exposes `kind = "macsec"`, validation, setup, newlink, changelink, dellink, info dump, and lower-net lookup.
- Generic netlink family: `macsec_fam` implements RXSC/RXSA/TXSA add, delete, update, dump, and offload update commands.

## Control flow

New MACsec links are created with a required lower `IFLA_LINK`. `macsec_newlink()` validates the lower Ethernet device, selects offload mode, calculates MTU overhead, registers the netdevice, links it as an upper, derives or reads SCI, initializes SecY defaults, applies optional link attributes, pushes the SecY into hardware offload when requested, and registers `macsec_handle_frame()` as the lower RX handler if needed.

Outbound packets enter `macsec_start_xmit()`. Hardware-offloaded devices attach MACsec metadata or insert a TX tag and transmit through the real device. Software devices either pass unprotected frames when `protect_frames` is disabled, drop when the SecY is not operational, or call `macsec_encrypt()` to add SecTAG/ICV, update PN, run AEAD encryption/authentication, count protected/encrypted stats, and transmit through the real device.

Inbound packets enter `macsec_handle_frame()` from the real-device RX handler. Non-MACsec frames go to `handle_not_macsec()`, which may pass them to the uncontrolled port or clone/deliver them to MACsec devices depending on validation policy and offload metadata. MACsec frames are validated, mapped to SCI/RXSC/RXSA, checked against replay window, decrypted/validated if needed, stripped back to the original Ethernet frame, reset for the MACsec netdevice, and delivered through GRO cells.

Generic netlink handlers add/delete/update RXSC, RXSA, and TXSA objects under RTNL, validate key/PN lengths including XPN variants, propagate changes to offload ops, and roll back state on errors. Dump paths collect software or hardware stats and serialize SecY, TXSC, TXSA, RXSC, and RXSA state.

## Dependencies

This file depends on kernel crypto AEAD `"gcm(aes)"`, netdevice/rtnetlink/generic-netlink APIs, RCU and refcounting, per-CPU stats, GRO cells, metadata dst for MACsec offload, VLAN filter propagation, PHY and MAC offload hooks via `struct macsec_ops`, and UAPI definitions from `<uapi/linux/if_macsec.h>`.

## Integration points

- Registers `MODULE_ALIAS_RTNL_LINK("macsec")` and `MODULE_ALIAS_GENL_FAMILY("macsec")`.
- Installs a receive handler on the lower Ethernet device and keeps a per-lower-device list of MACsec SecYs.
- Exports `macsec_get_real_dev()` and `macsec_netdev_is_offloaded()` for other kernel components.
- Propagates open/stop, MAC address, multicast/unicast filters, VLAN filters, MTU, features, and carrier state to/from the lower device.
- Integrates with MAC/PHY offload drivers through `mdo_add_secy`, `mdo_del_secy`, `mdo_upd_secy`, SA/SC operations, stats operations, and optional PHY TX-tag insertion.

## Risks

- PN update and replay-window handling are security-critical; wrap disables TX SA and can mark the SecY non-operational.
- AEAD request lifetime spans synchronous and asynchronous crypto completions; refcounts and `dev_hold()`/`dev_put()` must stay balanced.
- Offload transitions are intentionally restricted when the device is running or already configured; relaxing this would need rule migration support.
- Validation policy differences (`disabled`, `check`, `strict`) affect whether untagged, unknown-SCI, unused-SA, or invalid frames are delivered or dropped.
- XPN PN recovery and half-window comparisons are subtle and can fail around wrap boundaries.
- Lower-device unregister must tear down all MACsec uppers, unregister the RX handler, and preserve RCU safety.

## Test/build signals

- Build requires MACsec support, crypto AEAD/GCM(AES), rtnetlink, and generic netlink; optional paths depend on PHY/MAC offload providers.
- Runtime tests should create MACsec devices, configure TX/RX SAs through generic netlink, send protected and encrypted traffic, validate replay protection, PN wrap behavior, strict/check/disabled validation modes, XPN ciphers, and MTU overhead enforcement.
- Offload tests should exercise MAC and PHY modes, VLAN filter propagation, TX tag insertion, and rollback when offload ops fail.
- Stats dumps through generic netlink should match traffic counters for SecY, TXSC/TXSA, and RXSC/RXSA.
