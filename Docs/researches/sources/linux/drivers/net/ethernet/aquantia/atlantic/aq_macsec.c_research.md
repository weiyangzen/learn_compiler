# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_macsec.c

## Purpose
Implements Atlantic hardware MACsec integration with the Linux MACsec offload API. It maps software SecY/SC/SA objects to hardware indices, programs ingress/egress security channels and associations, maintains keys and counters, handles enable/reapply work, and exposes MACsec stats for ethtool.

## Important APIs/Data Structures
Exports `const struct macsec_ops aq_macsec_ops` and public functions `aq_macsec_init`, `aq_macsec_free`, `aq_macsec_enable`, `aq_macsec_work`, `aq_macsec_get_stats`, and counter helpers. Internal helpers translate MAC addresses, rotate keys to hardware word order, map SC/SA layouts, clear TX/RX SCs/SAs, apply config, and read common/SA/SC counters through `macsec/macsec_api.h`.

## Control Flow
Linux MACsec callbacks add/update/delete SecY, TXSA, RXSC, and RXSA entries. Locked wrappers take RTNL and `macsec_mutex`, check device state, then call implementation helpers. Add paths allocate a free software index, store kernel object pointers and keys, program hardware, and set busy bits. Delete paths clear hardware and/or software state. `aq_macsec_enable` initializes hardware classifer/control state and applies saved config. Periodic work checks TX SA packet-number expiration and updates stats.

## Dependencies
Compiled only with `CONFIG_MACSEC`. Depends on Linux MACsec core, RTNL locking, Atlantic NIC state, `aq_hw_s`, `aq_nic_s`, and the low-level MACsec MSS API.

## Integration Points
Attached to netdev MACsec offload support by other Atlantic initialization code. `aq_ethtool.c` consumes stats and counts. Driver service work calls `aq_macsec_work`.

## Risks
Security-sensitive key ordering, PN handling, and clear semantics must be exact. Hardware supports multiple SC/SA packing modes, so index mapping errors can corrupt unrelated channels. Software object pointers must not outlive MACsec core objects. Locking must prevent concurrent reconfiguration while the device resets.

## Test/Build Signals
Build with `CONFIG_MACSEC=y/m`. Runtime tests need MACsec offload add/update/delete for SecY, TXSA, RXSC, RXSA, link reopen/reapply, stats reads, PN exhaustion handling, and traffic validation for encrypt/protect/validate modes.
