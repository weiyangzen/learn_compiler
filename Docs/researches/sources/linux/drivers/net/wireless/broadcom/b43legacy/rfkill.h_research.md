# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/rfkill.h

## Purpose
This header declares the b43legacy hardware RF-kill polling interface.

## Important APIs/Data Structures
It forward-declares `struct ieee80211_hw` and `struct b43legacy_wldev`, then declares `b43legacy_rfkill_poll(struct ieee80211_hw *hw)` and `b43legacy_is_hw_radio_enabled(struct b43legacy_wldev *dev)`.

## Control Flow
The header has no runtime control flow. mac80211-facing setup code can register `b43legacy_rfkill_poll` as a polling callback, and internal code can query the hardware radio state through `b43legacy_is_hw_radio_enabled`.

## Dependencies
The declarations depend only on forward-declared mac80211 and b43legacy types. The implementation depends on radio and SSB helpers.

## Integration Points
This is the small contract between b43legacy core setup and `rfkill.c`. The poll callback bridges mac80211 rfkill infrastructure to the device-specific radio switch handling.

## Risks
Callers must pass initialized driver objects; the implementation assumes `hw_to_b43legacy_wl(hw)` and `wl->current_dev` are valid. There are no configuration stubs, so build files must compile the implementation whenever this header is used.

## Test/Build Signals
Compile b43legacy with RF-kill polling enabled through mac80211. Runtime validation is covered by `rfkill.c` switch polling and radio state synchronization.
