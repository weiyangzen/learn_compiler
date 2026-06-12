# Research: sources/linux/net/ethtool/tsinfo.c

## Purpose
Implements ethtool netlink timestamp capability and statistics reporting, including optional provider-specific queries and dump support over netdev and PHY timestamp providers.

## Important APIs/Data Structures
- `struct tsinfo_req_info` extends request data with a `hwtstamp_provider_desc`.
- `struct tsinfo_reply_data` stores `kernel_ethtool_ts_info` and optional `ethtool_ts_stats`.
- `ts_parse_hwtst_provider()` parses shared nested provider attributes for both tsinfo and tsconfig.
- `struct ethnl_tsinfo_dump_ctx` tracks dump request/reply allocations and positions for netdevs, PHY indices, and PHC qualifiers.

## Control Flow
GET parses an optional provider descriptor. `tsinfo_prepare_data()` enters ethtool ops and either fetches timestamp info for the specified PHC/provider or obtains optional stats plus default timestamp info. Reply sizing/filling emits timestamping, TX type, RX filter bitsets, PHC/provider metadata, source/PHY index, and optional TX stats.

DUMP allocates per-dump request/reply objects, optionally pins a requested device, then iterates netdev timestamp providers and PHY timestamp providers. Each dump item prepares a reply, calls the appropriate provider callback, normalizes software timestamping bits, fills the header and payload, and advances cursor fields.

## Dependencies
- `net/netdev_lock.h` and RTNL for dump locking.
- Timestamp info helpers `__ethtool_get_ts_info()`, `ethtool_get_ts_info_by_phc()`, `phy_ts_info()`, and topology iteration through `dev->link_topo`.
- Driver callback `get_ts_stats`.
- Shared timestamp string tables and bitset helpers.

## Integration Points
- Registered through `ethnl_tsinfo_request_ops` for normal request handling.
- Dump lifecycle functions `ethnl_tsinfo_start()`, `ethnl_tsinfo_dumpit()`, and `ethnl_tsinfo_done()` are used by ethtool generic-netlink dump dispatch.
- Provides `ts_parse_hwtst_provider()` to `tsconfig.c`.

## Risks
- Dump cursor state spans netdev, PHY, and qualifier iteration; incorrect reset ordering can skip or repeat providers.
- `ethnl_tsinfo_dump_one_phydev()` calls `phy_has_tsinfo(phydev)` and must only receive valid PHY pointers from topology paths.
- Optional stats are reported only when `ETHTOOL_FLAG_STATS` is set and unset counters are skipped.

## Test/Build Signals
- `BUILD_BUG_ON()` ensures timestamp bitsets fit in 32 bits.
- Runtime dump can return `-EOPNOTSUPP` per provider and continue.
- No file-local KUnit test is present.
