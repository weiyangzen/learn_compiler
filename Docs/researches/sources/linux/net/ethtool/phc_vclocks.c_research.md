# Research: sources/linux/net/ethtool/phc_vclocks.c

## Purpose
`phc_vclocks.c` implements the PHC_VCLOCKS netlink GET command. It reports virtual PTP hardware clock indexes associated with a netdevice.

## Important APIs/Data Structures
- `struct phc_vclocks_reply_data` stores the number of virtual clocks and a dynamically allocated index array.
- `phc_vclocks_prepare_data()` calls `ethtool_get_phc_vclocks()` under `ethnl_ops_begin()/complete`.
- `phc_vclocks_reply_size()` reserves attributes only when at least one virtual clock exists.
- `phc_vclocks_fill_reply()` emits `ETHTOOL_A_PHC_VCLOCKS_NUM` and `ETHTOOL_A_PHC_VCLOCKS_INDEX`.
- `phc_vclocks_cleanup_data()` frees the returned index array.

## Control Flow
The generic netlink layer parses the device header and calls the prepare callback. The callback starts ethtool ops, obtains the virtual clock count and index array, completes ethtool ops, and returns success. If the count is zero or negative, the reply contains no PHC vclock attributes. If positive, the fill callback emits the count and raw s32 index array.

## Dependencies
This file depends on `ethtool_get_phc_vclocks()`, shared netlink helpers, netdevice locking supplied by the generic dispatcher, and kernel allocation/freeing conventions for the returned index array.

## Integration Points
`netlink.c` registers `ethnl_phc_vclocks_request_ops` for `ETHTOOL_MSG_PHC_VCLOCKS_GET` and dump handling. Timestamp/PHC functionality elsewhere in ethtool can expose base PHC information, while this file specifically reports virtual clock indexes.

## Risks
The prepare function stores `data->num` directly from `ethtool_get_phc_vclocks()` but returns the `ethnl_ops_begin()` result, so negative counts are treated as no data rather than errors. This appears intentional only if the provider uses non-positive counts as absence. Reply sizing and filling must stay consistent with `sizeof(s32) * num`.

## Test/Build Signals
Tests should cover no virtual clocks, one or more virtual clocks, allocation cleanup, and devices where the provider returns a negative count. Build signals include command registration in `netlink.c` and visibility of `ethtool_get_phc_vclocks()`.
