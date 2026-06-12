# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_vf_lib.h

## Purpose
`wx_vf_lib.h` declares VF-side register programming helpers for MSI-X, unicast filters, RSS, Tx rings, and Rx rings.

## important APIs/data structures
The declared functions operate on `struct wx_q_vector`, `struct wx`, `struct net_device`, and `struct wx_ring`. They are the public boundary for VF ring and interrupt configuration in `wx_vf_lib.c`.

## control flow
The header has no direct logic. Its functions are called from VF open/configure paths after resources are allocated and before interrupts/traffic are fully enabled.

## Dependencies
Consumers require the shared `struct wx` and ring/vector types from `wx_type.h`. Implementations rely on VF register definitions in `wx_vf.h`.

## integration points
`wx_vf_common.c` includes this header to configure VF Tx, Rx, MSI-X, and address filters. VF-specific drivers normally use these helpers indirectly through `wx_vf_common.c`.

## Risks
The header only exposes a subset of internal VF helpers, so adding new VF setup steps requires coordinated updates here and in callers. Prototype drift would break VF driver builds.

## test/build signals
Build validation is prototype agreement between `wx_vf_common.c` and `wx_vf_lib.c`. Runtime signals are successful interrupt moderation, RSS, Tx, and Rx setup during VF open.
