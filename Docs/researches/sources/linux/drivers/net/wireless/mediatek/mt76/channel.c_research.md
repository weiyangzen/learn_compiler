# Research: sources/linux/drivers/net/wireless/mediatek/mt76/channel.c

## Purpose

This file implements mt76 channel-context and remain-on-channel helpers shared by mt76 chip drivers. It maps mac80211 channel contexts to mt76 PHY objects, manages per-VIF link objects including multi-link/offchannel cases, aborts conflicting scans or ROC operations, and invokes driver-specific VIF link add/remove callbacks.

## Important APIs and Data Structures

- `mt76_add_chanctx()`, `mt76_remove_chanctx()`, and `mt76_change_chanctx()` implement channel-context lifecycle.
- `mt76_assign_vif_chanctx()`, `mt76_unassign_vif_chanctx()`, and `mt76_switch_vif_chanctx()` bind and move VIF links across contexts/PHYs.
- `mt76_get_vif_phy_link()` and `mt76_put_vif_phy_link()` provide temporary offchannel link handling.
- `mt76_remain_on_channel()`, `mt76_cancel_remain_on_channel()`, `mt76_abort_roc()`, and `mt76_roc_complete()` implement ROC lifecycle.
- Key state includes `struct mt76_phy`, `struct mt76_dev`, `struct mt76_chanctx`, `struct mt76_vif_link`, and `struct mt76_vif_data`.

## Control Flow

Adding a channel context selects the PHY from `dev->band_phys` for the requested band, aborts a scan on that PHY, and programs the channel if no current context is active. Changing a context reacts only to width or radar changes, aborts ROC if needed, cancels MAC work, and reprograms the channel under the device mutex.

Assigning a VIF obtains or allocates the link object for the mac80211 link configuration, assigns the context, calls the chip driver's `vif_link_add()`, and publishes multi-link state with RCU when needed. Unassigning reverses this by calling `vif_link_remove()` and clearing the context.

Switching contexts can update the PHY, optionally swap contexts, remove and re-add links when the PHY changes, then update each link's context and beacon monitor timestamp.

Remain-on-channel resolves the correct band PHY, rejects conflicts with existing ROC, scan, or MCU reset, gets a matching or temporary offchannel link, notifies offchannel state, sets the channel, notifies mac80211 readiness, and schedules delayed completion. Completion restores the main channel when needed, clears ROC state, releases temporary links, and notifies mac80211 expiration.

## Dependencies

The file depends on `mt76.h`, mac80211 channel-context and ROC APIs, cfg80211 channel definitions, delayed work, RCU link pointers, mutex protection through `dev->mutex`, and driver callbacks in `dev->drv`.

## Integration Points

- Chip drivers can use these helpers as mac80211 channel-context operation implementations.
- Driver-specific behavior is injected through `dev->drv->vif_link_add()` and `vif_link_remove()`.
- Scan handling integrates with `mt76_abort_scan()`.
- Channel programming goes through `__mt76_set_channel()` and offchannel helpers.
- mac80211 receives ROC readiness and expiration notifications.

## Risks

- Link allocation and RCU publication must stay synchronized with driver add/remove callbacks.
- Monitor VIFs with zero MAC addresses are intentionally skipped in assign/unassign paths.
- Context switching between PHYs must avoid leaving stale `old_phy->chanctx` or link contexts.
- ROC state overlaps with scan, MAC work, MCU reset, and channel context changes.
- Temporary offchannel links must always be released on failure and completion paths.

## Test/Build Signals

Build coverage comes from `channel.o` in the mt76 core. Runtime validation should cover channel context add/remove/change, multi-band PHY selection, VIF assignment and switching, scan abort conflicts, ROC success/cancel/timeout, offchannel restoration, monitor VIF edge cases, and driver callback failures.
