# Research: sources/linux/drivers/net/wireless/realtek/rtl818x/rtl8187/rfkill.h

## Purpose
This header declares the RTL8187 RF-kill lifecycle and polling functions used by the main USB driver.

## Important APIs/Data Structures
The public prototypes are `rtl8187_rfkill_init(struct ieee80211_hw *hw)`, `rtl8187_rfkill_poll(struct ieee80211_hw *hw)`, and `rtl8187_rfkill_exit(struct ieee80211_hw *hw)`.

## Control Flow
There is no runtime control flow in the header. It enables `dev.c` to wire RF-kill initialization, polling, and cleanup to the implementations in `rfkill.c`.

## Dependencies
The header assumes `struct ieee80211_hw` is visible to translation units including it. It has only include guards and no direct includes.

## Integration Points
`dev.c` includes this header, calls init and exit from probe/disconnect, and assigns `rtl8187_rfkill_poll()` to `ieee80211_ops.rfkill_poll`.

## Risks
Because the header does not include mac80211 itself, include order matters. Prototype drift from `rfkill.c` would break builds.

## Test/Build Signals
Successful compilation of `dev.c` and `rfkill.c` in the same module verifies the contract. Runtime signals are covered by RF-kill logs and wiphy hardware-state updates.
