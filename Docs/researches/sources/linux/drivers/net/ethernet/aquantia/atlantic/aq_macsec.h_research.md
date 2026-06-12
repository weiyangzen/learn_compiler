# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_macsec.h

## Purpose
Declares Atlantic MACsec state, stats, limits, and public API when Linux MACsec support is enabled.

## Important APIs/Data Structures
Defines `AQ_MACSEC_MAX_SC` and `AQ_MACSEC_MAX_SA` as 32. `enum aq_macsec_sc_sa` describes hardware packing modes for SAs per SC. Stats structures cover common ingress/egress counters, RX SA counters, TX SA counters, and TX SC counters. `struct aq_macsec_txsc` and `struct aq_macsec_rxsc` cache hardware index, busy bits, software MACsec object pointers, keys per association number, and stats. `struct aq_macsec_cfg` owns TX/RX busy bitmaps, channel arrays, common stats, and packing mode. The header declares `aq_macsec_ops` and lifecycle/stats helpers.

## Control Flow
No executable flow. Conditional compilation wraps all declarations in `#if IS_ENABLED(CONFIG_MACSEC)`, so users must compile feature paths only when MACsec is available.

## Dependencies
Includes `linux/netdevice.h` and `net/macsec.h`, and forward-declares `struct aq_nic_s`.

## Integration Points
`aq_macsec.c` implements this contract. `aq_ethtool.c` uses the stats/count functions to extend ethtool statistics. NIC setup uses init/free/enable/work hooks.

## Risks
Stored pointers to kernel MACsec objects require strict lifetime discipline in implementation. Array limits and busy bitmaps must match hardware capacity and packing mode. Feature guards mean callers need matching `CONFIG_MACSEC` guards.

## Test/Build Signals
Compilation with MACsec disabled should exclude these declarations from dependent code paths. With MACsec enabled, MACsec offload operations and ethtool MACsec stats should compile and operate.
