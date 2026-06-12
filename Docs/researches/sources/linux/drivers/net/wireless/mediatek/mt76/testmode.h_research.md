# Research: sources/linux/drivers/net/wireless/mediatek/mt76/testmode.h

## Purpose
This header defines the shared mt76 nl80211 testmode ABI: attributes, states, TX modes, RX/statistics attributes, timeout, and the exported netlink policy declaration.

## Important APIs/Data Structures
The central definitions are `enum mt76_testmode_attr`, `enum mt76_testmode_stats_attr`, `enum mt76_testmode_rx_attr`, `enum mt76_testmode_state`, and `enum mt76_testmode_tx_mode`. It also declares `extern const struct nla_policy mt76_tm_policy[NUM_MT76_TM_ATTRS]`.

## Control Flow
There is no executable control flow. The enums define how `testmode.c` parses commands, records parameter presence, validates state/rate ranges, and emits netlink dump attributes.

## Dependencies
It includes `<net/netlink.h>` and is consumed by mt76 core and chip drivers that implement `test_ops`.

## Integration Points
Userspace test tools must match these numeric attributes. Chip drivers use the same enums to interpret `DRV_DATA` and generic parameters during test calibration, continuous TX, RX statistics, or offload firmware test states.

## Risks
Changing enum order is ABI-sensitive because nl80211 testmode payloads use numeric IDs. The comment for `MT76_TM_STATS_ATTR_TX_DONE` is duplicated as queued, which could mislead readers even though the enum value is correct.

## Test/Build Signals
Build validates that policy arrays and dumps cover the enum count. Runtime validation comes from testmode commands successfully round-tripping attributes and rejecting out-of-range state/mode values.
