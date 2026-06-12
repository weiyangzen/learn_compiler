# Research: sources/linux/drivers/net/wireless/broadcom/b43/rfkill.h

## Purpose
`rfkill.h` exposes the b43 rfkill polling and hardware radio-state APIs to the rest of the driver while keeping implementation details in `rfkill.c`.

## Important APIs/Data Structures
- Forward declares `struct ieee80211_hw` and `struct b43_wldev`.
- Declares `b43_rfkill_poll(struct ieee80211_hw *hw)`.
- Declares `b43_is_hw_radio_enabled(struct b43_wldev *dev)`.

## Control Flow
The header has no runtime control flow. It lets mac80211-facing setup code register or call the poll routine and lets other b43 code query raw hardware radio-enable state.

## Dependencies
- Depends on b43/mac80211 types by forward declaration only, keeping include cost low.
- The implementation depends on `b43.h`, but this header does not force that dependency onto every includer.

## Integration Points
- Integrated by b43 driver setup code that wires `b43_rfkill_poll()` into the wireless hardware object.
- Integrated by any internal code that needs a direct hardware radio-enable query through `b43_is_hw_radio_enabled()`.

## Risks
- Callers must pass valid initialized b43/mac80211 objects; the header cannot express locking or lifetime rules.
- The boolean returned by `b43_is_hw_radio_enabled()` means hardware enabled, not rfkill blocked.

## Test/Build Signals
- Header guard `B43_RFKILL_H_` prevents duplicate declarations.
- Successful build validates prototype consistency with `rfkill.c`.
- Runtime validation belongs to rfkill state transitions and hardware-switch polling.
