# Research: sources/linux/net/ethtool/pause.c

## Purpose
`pause.c` implements ethtool netlink PAUSE GET/SET operations. It reports and configures pause autonegotiation, RX pause, TX pause, and optional pause statistics from aggregate, eMAC, or pMAC sources.

## Important APIs/Data Structures
- `struct pause_req_info` extends the common request with `enum ethtool_mac_stats_src`.
- `struct pause_reply_data` stores `struct ethtool_pauseparam` and `struct ethtool_pause_stats`.
- `pause_parse_request()` validates that a stats source is requested only with `ETHTOOL_FLAG_STATS`.
- `pause_prepare_data()` calls `get_pauseparam()` and optional `get_pause_stats()`.
- `pause_put_stats()` emits source and nested pause stat counters, omitting fields set to `ETHTOOL_STAT_NOT_SET`.
- `ethnl_pause_request_ops` registers GET, SET, and notification handling.

## Control Flow
GET parsing defaults stats source to aggregate. If userspace supplies a source without setting the stats flag, parsing fails. Preparation requires `get_pauseparam`, initializes stats, begins ethtool ops, rejects eMAC/pMAC stats when the device lacks MAC Merge support, reads pause parameters, and optionally reads stats. The reply always includes autoneg/RX/TX booleans and includes stats only when requested.

SET validation requires both get and set pause callbacks. The setter reads current parameters, updates requested booleans through `ethnl_update_bool32()`, returns zero for no-op requests, and calls `set_pauseparam()` for real changes.

## Dependencies
The file depends on netlink helpers, driver `get_pauseparam`, `set_pauseparam`, and optional `get_pause_stats` callbacks. eMAC and pMAC source validation depends on `__ethtool_dev_mm_supported()` from `mm.c`.

## Integration Points
`netlink.c` maps PAUSE GET/SET/NTF to `ethnl_pause_request_ops`. `ioctl.c` provides the legacy pause frontend to the same driver callbacks. MAC Merge support in `mm.c` controls whether pMAC/eMAC stats source requests are valid.

## Risks
Stats source attributes are rejected for SET and require `ETHTOOL_FLAG_STATS` for GET, so user tooling must set flags correctly. eMAC/pMAC stats require MAC Merge support but still depend on the driver returning meaningful counters. The setter reads current state without an explicit `ethnl_ops_begin()` in this file because the generic SET path already handles it.

## Test/Build Signals
Tests should cover GET without stats, GET with aggregate/eMAC/pMAC stats, stats source without stats flag, unsupported MAC Merge source, no-op SET, SET unsupported callbacks, rejected stats source in SET, and PAUSE notification after changes.
