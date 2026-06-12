# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/qos_headroom.sh

## Purpose
Validates mlxsw headroom and buffer accounting under DCB ETS/PFC and TC qdisc modes on a no-cable port.

## Important APIs and Data Structures
Uses `swp=$NETIF_NO_CABLE` and helper getters for DCB JSON state: priority-to-buffer, priority PFC, priority-to-TC, buffer sizes, and total size. Tests cover defaults, ETS, MTU impact, PFC delay, TC priomap, TC buffer sizes, internal SPAN buffers, and TC+internal buffer combinations.

## Control Flow
After `setup_wait`, each test mutates DCB or TC state and checks exact mappings or relative buffer sizes. PFC tests enable lossless priorities and compare headroom changes. TC tests add/delete qdiscs, set buffer sizes, and verify constraints before and after qdisc lifetime events. Internal buffer tests add egress mirroring to expose hidden buffer accounting.

## Dependencies
Sources `lib.sh` and `devlink_lib.sh`; uses `dcb -j`, `jq`, `tc`, `mtu_set/restore`, `devlink_cell_size_get`, and `bail_on_lldpad`.

## Integration Points
Integrates DCB buffer management, qdisc mode, MTU-derived headroom, PFC configuration, SPAN internal buffers, and mlxsw devlink cell sizing.

## Risks
Exact mapping strings are brittle to DCB output shape. Buffer-size comparisons assume deterministic hardware resource calculations. The no-cable port must still expose DCB state. lldpad must not interfere.

## Test/Build Signals
Signals are exact mapping checks, accepted/rejected DCB operations in the right mode, and expected buffer size relationships. `NUM_NETIFS=0`; requires `NETIF_NO_CABLE` and DCB support.
