# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00config.c

## Purpose
`rt2x00config.c` implements generic configuration translation from mac80211 state into rt2x00 driver callback structures. It handles interface identity, ERP/timing, antenna selection and software diversity setup, channel/HT state, powersave autowakeup scheduling, monitor mode, retry limits, TX power, and link tuner resets.

## Important APIs/Data Structures
Public functions are `rt2x00lib_config_intf()`, `rt2x00lib_config_erp()`, `rt2x00lib_config_antenna()`, and `rt2x00lib_config()`. They populate `struct rt2x00intf_conf`, `struct rt2x00lib_erp`, `struct antenna_setup`, and `struct rt2x00lib_conf`, then dispatch to callbacks in `rt2x00dev->ops->lib`.

## Control Flow
Interface config chooses TSF sync mode from interface type, fills MAC/BSSID arrays, sets update flags, and calls `config_intf`. ERP config derives slot/SIFS/PIFS/DIFS/EIFS timing, basic rates, beacon interval, AID, last beacon timestamp, and optional HT operation mode before calling `config_erp`. Antenna config translates `ANTENNA_SW_DIVERSITY` into active hardware antenna choices, stops RX while changing antenna, calls `config_ant`, resets the link tuner, updates active antenna state, and restarts RX. Device config computes HT40 center channel, fills RF/channel info, updates flags and cached runtime fields, calls `config`, resets link tuning on channel changes, and schedules autowakeup for powersave if required.

## Dependencies
The file depends on mac80211 configuration structures, rt2x00 capability flags, queue start/stop helpers, link tuner helpers, and timing constants from `rt2x00.h`/`rt2x00lib.h`.

## Integration Points
`rt2x00mac_*` handlers call these helpers when mac80211 reports interface, BSS, antenna, or hardware config changes. Hardware drivers receive already-normalized configuration through `rt2x00lib_ops` callbacks.

## Risks
HT40 center channel calculation assumes channel tables contain the derived center channel. Antenna diversity changes stop and restart RX, so incorrect radio-state checks can disrupt traffic. Powersave autowakeup arithmetic depends on beacon timing and can underflow if beacon interval/DTIM values are unexpected. MAC/BSSID clearing behavior affects ACK and association behavior when interfaces are removed.

## Test/Build Signals
Build signal is compilation with mac80211 API compatibility. Runtime signals include successful interface add/remove, channel changes including HT20/HT40, powersave wake/sleep scheduling, antenna changes without RX stalls, and hardware callbacks receiving correct update flags.
