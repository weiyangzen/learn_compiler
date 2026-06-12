# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7925/testmode.c

## Purpose
This file implements MT7925 vendor testmode command and dump handling. It parses nested netlink driver data, switches firmware test mode on/off, sends testmode set/query MCU commands, and returns fixed-size event responses.

## Important APIs/Data Structures
Key APIs are `mt7925_testmode_cmd()` and `mt7925_testmode_dump()`. Internal structures include `mt7925_tm_cmd`, `mt7925_tm_evt`, and the `mt7925_tm_policy` netlink attribute policy. The code uses `uni_cmd_testmode_ctrl`, `mt7925_rftest_cmd`, `MT7925_EVT_RSP_LEN`, and `MT76_TM_ATTR_DRV_DATA`.

## Control Flow
Set handling copies the user command into a firmware RF-test command, locks the mt76 mutex, detects switch-mode actions, disables runtime power management and wakes the device before entering test mode, verifies testmode is enabled, sends `MCU_UNI_CMD(TESTMODE_CTRL)`, and restores normal state/PM when requested. Query handling formats the command payload, sends either `MCU_UNI_QUERY(TESTMODE_CTRL)` or `MCU_UNI_QUERY(TESTMODE_RX_STAT)` based on padding command ID, copies response bytes after the MCU event header, and returns them through `nla_put()`.

## Dependencies
It depends on mac80211 testmode state, cfg80211 netlink parsing, MT7925 MCU command formats, mt76 power-management helpers, and monitor-mode configuration.

## Integration Points
The functions are declared in `mt7925.h` and are expected to be wired into MT7925 mac80211 ops. Testmode is integrated with firmware through the unified MCU testmode control/query commands.

## Risks
The query path copies a fixed 512-byte response from `skb->data + 8`, so malformed or shorter firmware responses would be risky if not guaranteed by MCU code. Test mode requires monitor mode and running state; PM disable/enable ordering matters to avoid sleeping during RF tests.

## Test/Build Signals
Build validates netlink policy and MCU types. Runtime signals include `-ENOTCONN` outside monitor/running/test state, successful testmode switch to ON/OFF, valid query responses, and PM restoration after returning to normal mode.
