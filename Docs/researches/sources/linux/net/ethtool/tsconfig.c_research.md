# Research: sources/linux/net/ethtool/tsconfig.c

## Purpose
Implements ethtool netlink GET/SET for active hardware timestamp configuration: selected provider, TX timestamp type, RX filter, and timestamp flags.

## Important APIs/Data Structures
- `struct tsconfig_reply_data` stores `hwtstamp_provider_desc` and current `kernel_hwtstamp_config` fields encoded as bitsets.
- `ethnl_tsconfig_get_policy` and `ethnl_tsconfig_set_policy` validate GET/SET attributes.
- `ethnl_tsconfig_request_ops` registers GET and SET handlers.
- Provider selection uses `struct hwtstamp_provider`, `hwtstamp_provider_desc`, and `enum hwtstamp_source`.

## Control Flow
GET requires `ndo_hwtstamp_get`, retrieves current config with `dev_get_hwtstamp_phylib()`, then determines the selected provider from `dev->hwprov` or fallback timestamp info via `__ethtool_get_ts_info()`. Replies emit compact or verbose bitsets and a nested provider descriptor.

SET validates that both `ndo_hwtstamp_set` and `ndo_hwtstamp_get` exist. It optionally parses a provider descriptor and resolves it to either netdev timestamping or phylib timestamping. If the provider changes, current config is reset and `dev->hwprov` is replaced under RTNL with RCU freeing. TX and RX bitsets are constrained to exactly one selected bit; flags are updated as a bitset. After `net_hwtstamp_validate()`, modified config is applied with `dev_set_hwtstamp_phylib()`, then a fresh set reply is sent.

## Dependencies
- Timestamp provider parsing from `ts.h`/`tsinfo.c`.
- Net timestamping APIs: `dev_get_hwtstamp_phylib()`, `dev_set_hwtstamp_phylib()`, `net_hwtstamp_validate()`.
- Provider lookup helpers `ethtool_net_get_ts_info_by_phc()` and `ethtool_phy_get_ts_info_by_phc()`.
- RCU pointer replacement for `dev->hwprov`.

## Integration Points
- Shares timestamp bitset string names with `strset.c` and `tsinfo.c`.
- Integrates netdev and phylib timestamp providers into one netlink config surface.
- SET deliberately has no notification, but it sends a direct `ETHTOOL_MSG_TSCONFIG_SET_REPLY`.

## Risks
- `tsconfig_prepare_data()` returns `-ENODEV` from inside the fallback provider branch without calling `ethnl_ops_complete()`, visible as a possible unbalanced ops path.
- Provider change disables current timestamping before replacing `dev->hwprov`; partial failures can affect active timestamping.
- TX/RX filters are represented as bitsets but only one bit is allowed, so validation must remain strict.

## Test/Build Signals
- Build checks `BUILD_BUG_ON()` constraints for 32-bit bitset sizes.
- Extack covers PHC not in topology and readback failures after set.
- No local unit test exists.
