# Research: sources/linux/net/ethtool/strset.c

## Purpose
Serves ethtool netlink string-set queries. It returns static global string sets and per-device/per-PHY string sets, with support for count-only responses.

## Important APIs/Data Structures
- `struct strset_info` describes whether a set is per-device, whether strings must be freed, its count, and string storage.
- `info_template[]` maps `ETH_SS_*` ids to static tables or per-device behavior.
- `struct strset_req_info` records requested set ids and `counts_only`.
- `struct strset_reply_data` contains one `strset_info` per string-set id.
- `ethnl_strset_request_ops` allows device-less GETs for global string sets.

## Control Flow
`strset_parse_request()` optionally parses nested string-set ids and count-only mode, rejecting unknown ids. `strset_prepare_data()` copies the static template. For device-less requests it rejects per-device ids; for device requests it resolves the PHY and calls `strset_prepare_set()` for included per-device sets. That helper obtains counts and strings from driver `get_sset_count()`/`get_strings()` or PHY ops for PHY stats. Reply sizing and filling mirror included sets and optionally include each string's index and value.

## Dependencies
- Static string tables from ethtool common code: feature, RSS hash, tunable, PHY tunable, link mode, message class, WoL, timestamping, UDP tunnel, and standard stats strings.
- Device callbacks `get_sset_count()` and `get_strings()`.
- PHY fallback via `ethtool_phy_ops`.
- Netlink string helpers such as `ethnl_put_strz()` and nested attribute helpers.

## Integration Points
- The stats string arrays defined in `stats.c` are exposed here through `ETH_SS_STATS_*`.
- Timestamp string arrays are reused by `tsconfig.c` and `tsinfo.c`.
- `allow_nodev_do = true` enables global string-set queries without a netdev.

## Risks
- `req_ids` is a 32-bit bitmask, guarded by `BUILD_BUG_ON`; adding enough `ETH_SS_*` ids would require widening.
- Per-device string memory is dynamically allocated and must be released by `strset_cleanup_data()` on every error path.
- Count-only mode bypasses string retrieval, so callers must not assume `strings` is populated when only counts were requested.

## Test/Build Signals
- Build depends on all referenced string tables remaining available.
- Extack/errors cover per-device strings requested without a device and unknown set ids.
- No direct unit tests are included in this file.
