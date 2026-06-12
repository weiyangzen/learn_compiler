# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7921/testmode.c

## Purpose
This file exposes MT7921 vendor testmode control through mac80211/cfg80211 testmode hooks. It accepts driver-private netlink attributes for RF test commands and queries, then forwards them to firmware through `MCU_CE_CMD(TEST_CTRL)`.

## Important APIs and Data Structures
- `enum mt7921_testmode_attr` defines nested driver-private attributes for set, query, and response.
- `struct mt7921_tm_cmd` carries firmware action plus two 32-bit parameters.
- `struct mt7921_tm_evt` carries query response parameters back to userspace.
- `mt7921_tm_set()` switches testmode/normal mode and sends a firmware command.
- `mt7921_tm_query()` sends a query and extracts `struct mt7921_rftest_evt`.
- `mt7921_testmode_cmd()` and `mt7921_testmode_dump()` are the mac80211-facing entry points.

## Control Flow
Command handling first requires the phy to be running and the interface to be in monitor mode. It parses standard mt76 testmode attributes, then parses MT7921 private nested attributes. `SET` requests call `mt7921_tm_set`.

When switching into testmode, runtime PM is disabled, pending PM work is canceled, the chip is forced awake, and `phy->test.state` becomes `MT76_TM_STATE_ON`. Switching back to normal sends the firmware command first, then clears test state and re-enables PM.

Dump handling allows one response per netlink dump sequence using `cb->args[2]`, parses a `QUERY`, sends it to firmware, and emits `MT7921_TM_ATTR_RSP`.

## Dependencies
The code depends on cfg80211 netlink parsing, mt76 testmode policy and state helpers, MT7921 MCU RF-test structures from `mcu.h`, and connac PM wake/control helpers.

## Integration Points
`mt7921_ops` conditionally wires these functions through `CFG80211_TESTMODE_CMD` and `CFG80211_TESTMODE_DUMP` elsewhere in the driver. Firmware receives all actual RF-test operations, so this file is primarily validation, PM preparation, and netlink marshaling.

## Risks
- Query error handling calls `dev_kfree_skb(skb)` even on paths where `skb` must have been set by the MCU helper; future changes should preserve that assumption carefully.
- Testmode depends on monitor mode and running state, which can surprise userspace if mode setup is incomplete.
- Power-save disable/re-enable around testmode must remain balanced or later runtime PM can behave incorrectly.
- The attribute format is driver-private ABI and must stay compatible with userspace test tools.

## Test and Build Signals
Build coverage requires `CONFIG_NL80211_TESTMODE`. Runtime tests should verify rejected commands outside monitor mode, successful switch to testmode, successful query response packing, return to normal mode, and no PM work running while testmode is active.
