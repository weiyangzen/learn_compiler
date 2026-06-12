# Research: sources/linux/drivers/net/wireless/ti/wlcore/testmode.h

## Purpose

`testmode.h` declares the wlcore cfg80211 testmode command dispatcher used by the mac80211 operations table.

## Important APIs and Data Structures

- `wl1271_tm_cmd(struct ieee80211_hw *hw, struct ieee80211_vif *vif, void *data, int len)` parses and handles testmode netlink payloads.
- The header includes `<net/mac80211.h>` for `struct ieee80211_hw` and `struct ieee80211_vif`.

## Control Flow

- This header has no runtime control flow. It exposes the dispatcher implemented in `testmode.c`.

## Dependencies

- Depends on mac80211 type definitions.
- The implementation depends on cfg80211 testmode being available where the `CFG80211_TESTMODE_CMD()` macro is used.

## Integration Points

- `main.c` includes this header and places `wl1271_tm_cmd` in the `ieee80211_ops` table through `CFG80211_TESTMODE_CMD(wl1271_tm_cmd)`.
- `testmode.c` provides the implementation.

## Risks

- Prototype changes must match cfg80211/mac80211 testmode callback expectations and the implementation.
- The include guard closing comment uses `__WL1271_TESTMODE_H__` while the guard macro is `__TESTMODE_H__`; this is only cosmetic but inconsistent.

## Test and Build Signals

- Successful compilation of `main.c` and `testmode.c` validates this declaration.
- Runtime behavior is validated through the testmode command paths described in the `testmode.c` report.
