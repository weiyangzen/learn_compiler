# Research: sources/linux/net/mac80211/drop.h

## Purpose
`drop.h` defines mac80211-specific RX drop reasons and typed RX handler results. It maps internal RX outcomes to the kernel skb drop-reason namespace while preserving sparse type checking for `ieee80211_rx_result`.

## Important APIs/Data Structures
The core type is `typedef unsigned int __bitwise ieee80211_rx_result`. `MAC80211_DROP_REASONS_UNUSABLE(R)` lists unusable-frame drop reasons. `enum ___mac80211_drop_reason` holds raw numeric values, while `enum mac80211_drop_reason` casts them into `ieee80211_rx_result`. `RX_RES_IS_UNUSABLE(result)` tests whether a result belongs to the mac80211 unusable drop-reason subsystem.

## Control Flow
There is no executable control flow. Macro expansion creates both raw and typed enums from the same reason list. `RX_CONTINUE` maps to `SKB_CONSUMED`, and `RX_QUEUED` maps to `SKB_NOT_DROPPED_YET`; actual unusable drops start at `SKB_DROP_REASON_SUBSYS_MAC80211_UNUSABLE << SKB_DROP_REASON_SUBSYS_SHIFT`.

## Dependencies
The header depends on `<net/dropreason.h>` for kernel drop-reason constants and masks. It is consumed by RX code that returns or records mac80211 RX results.

## Integration Points
RX handlers use these constants to communicate whether a frame should continue, was queued, or was dropped for a specific unusable reason. Drop accounting and `kfree_skb_reason()` integration rely on the numeric namespace alignment.

## Risks
The reason list is order-sensitive because comments indicate offset groups and values become externally meaningful drop reasons. `RX_QUEUED` is explicitly not for `kfree_skb_reason()`. Any new reason must be added before the trailing macro marker and should preserve sparse typing by flowing through both enum definitions.

## Test/Build Signals
Sparse builds should catch misuse of `ieee80211_rx_result`. Kernel builds should validate that drop-reason constants remain in range for the mac80211 subsystem. Runtime signals include drop monitoring tools reporting specific mac80211 reasons rather than generic drops.
