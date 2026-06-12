# Research: sources/linux/net/ethtool/fec.c

## Purpose
This file implements ethtool netlink get/set support for Forward Error Correction modes, active FEC reporting, and optional FEC statistics and histograms.

## Important APIs and Data Structures
Local structures are `fec_req_info`, `fec_reply_data`, and nested `fec_stat_grp`. Public objects are `ethnl_fec_get_policy`, `ethnl_fec_set_policy`, and `ethnl_fec_request_ops`. Key helpers map between ethtool FEC bit flags and link mode bits, recalculate aggregate/per-lane stats, serialize histograms, and validate requested FEC modes.

## Control Flow
GET requires `get_fecparam`, calls the driver, optionally calls `get_fec_stats` when stats are requested, converts configured FEC flags into link mode bitsets, derives the active FEC link mode, and emits modes, auto flag, active mode, and optional stats. SET validates get/set callbacks, reads current FEC parameters, converts them into link mode bits plus auto state, applies requested bitset and auto updates, converts back into `struct ethtool_fecparam`, rejects unknown leftover link modes or empty FEC mode sets, and calls `set_fecparam()`.

## Dependencies
The file depends on bitset helpers, link mode names from `common.c`, driver `get_fecparam`/`set_fecparam`/`get_fec_stats`, ethtool stat initialization helpers, and netlink 64-bit attribute emission.

## Integration Points
It maps older `ETHTOOL_FEC_*` flags to the same named link-mode bitset vocabulary used elsewhere in ethtool. Stats integration is gated by `ETHTOOL_FLAG_STATS` in the request header.

## Risks
The conversion helper clears recognized FEC link bits and rejects any remaining bits; this prevents users from setting arbitrary link modes through the FEC API. Stats aggregation must handle total-only versus per-lane data and `ETHTOOL_STAT_NOT_SET`. Histogram ranges and values must stay aligned to avoid malformed nested replies.

## Test and Build Signals
Runtime signals include `FEC_GET` showing configured and active modes, `FEC_SET` rejecting empty or invalid mode sets, stats replies appearing only with stats flag and driver support, and driver errors propagating through netlink.
