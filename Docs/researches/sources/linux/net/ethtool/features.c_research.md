# Research: sources/linux/net/ethtool/features.c

## Purpose
This file implements ethtool netlink get/set support for netdevice feature flags: hardware-supported, wanted, active, and never-change feature sets.

## Important APIs and Data Structures
Local structures are `features_req_info` and `features_reply_data`, storing feature bitmaps as `u32` arrays sized by `ETHTOOL_DEV_FEATURE_WORDS`. Public objects are `ethnl_features_get_policy`, `ethnl_features_set_policy`, `ethnl_features_request_ops`, and direct action `ethnl_set_features()`. Helpers convert between `netdev_features_t`, `u32[]`, and `unsigned long` bitmaps.

## Control Flow
GET snapshots `dev->hw_features`, `dev->wanted_features`, `dev->features`, `NETIF_F_NEVER_CHANGE`, and an all-features mask into reply data, then emits them as named bitsets. SET requires a `WANTED` bitset, parses the header, locks RTNL and netdev ops, snapshots old active/wanted bitmaps, parses the requested wanted value/mask, rejects attempts to change non-ethtool feature bits, merges unmasked old wanted bits with requested bits, updates `dev->wanted_features`, calls `__netdev_update_features()`, optionally sends a set reply containing wanted and active differences, and calls `netdev_features_change()` if active features changed.

## Dependencies
The file depends on netdev locks, bitset helpers, feature string tables from `common.c`, `__netdev_update_features()`, and generic netlink reply helpers. It works directly on `struct net_device` feature fields.

## Integration Points
It bridges the netdev feature model to ethtool netlink. The set path is an action-like handler rather than only `ethnl_request_ops` because it sends a specialized `ETHTOOL_MSG_FEATURES_SET_REPLY`.

## Risks
Feature bit conversion assumes `NETDEV_FEATURE_COUNT` fits in `netdev_features_t`; masking in `ethnl_bitmap_to_features()` protects high bits. Non-ethtool bits must not be user-modifiable. Active features may differ from wanted after driver/core negotiation, so the set reply reports differences rather than assuming success equals requested state.

## Test and Build Signals
Runtime signals include `FEATURES_GET` showing stable named bitsets, SET rejecting non-ethtool bits, wanted features changing only under the request mask, active feature notifications when negotiated features change, and correct omit-reply behavior when requested.
