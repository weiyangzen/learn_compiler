# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_u32.h

## Purpose
This header exposes cxgb4 TC u32 offload support and provides a capability helper for callers.

## Important APIs/Data Structures
- `can_tc_u32_offload()` returns true when the netdevice advertises `NETIF_F_HW_TC` and the adapter has an initialized `tc_u32` table.
- `cxgb4_config_knode()` programs a u32 knode into hardware or records a supported link.
- `cxgb4_delete_knode()` removes a programmed knode and associated linked filters.
- `cxgb4_init_tc_u32()` and `cxgb4_cleanup_tc_u32()` allocate/free adapter u32 state.

## Control Flow
The inline capability check is normally called before parsing or deleting u32 rules. It gates the public C-file entry points so unsupported devices or uninitialized adapters return `-EOPNOTSUPP`.

## Dependencies
It includes `<net/pkt_cls.h>` for `tc_cls_u32_offload` and depends on `netdev2adap()` and `struct adapter` being visible from cxgb4 headers in including files.

## Integration Points
The TC setup path uses these declarations for u32 classifier commands. The adapter initialization path stores the result of `cxgb4_init_tc_u32()` in `adap->tc_u32`; teardown calls cleanup.

## Risks
The capability helper only checks feature flag and table existence. It does not validate protocol, action, or parser support; callers must still handle `cxgb4_config_knode()` failures. If `NETIF_F_HW_TC` changes dynamically, behavior follows the current netdev feature bits.

## Test/Build Signals
Build signals are successful inclusion with TC classifier types available. Runtime checks should confirm u32 commands return `-EOPNOTSUPP` when hardware TC is disabled or `adap->tc_u32` is absent, and succeed only after initialization.
