# Research: sources/linux/drivers/net/wireless/ath/carl9170/rx.c

## Purpose
`rx.c` is the carl9170 receive-side trap, command-response, and MPDU delivery path. It decodes USB RX buffers from firmware, separates command traps from 802.11 frame data, translates firmware PHY/MAC status into `ieee80211_rx_status`, handles power-save beacon inspection, and forwards valid frames to mac80211.

## Important APIs and Data Structures
Key entry points are `carl9170_rx()`, `carl9170_handle_command_response()`, and the internal stream/data splitters `carl9170_rx_stream()`, `__carl9170_rx()`, `carl9170_rx_untie_cmds()`, and `carl9170_rx_untie_data()`. The file consumes `struct ar9170_rx_head`, `struct ar9170_rx_phystatus`, `struct ar9170_rx_macstatus`, `struct carl9170_rsp`, and driver state in `struct ar9170`, including command sequencing, power-save fields, A-MPDU PLCP cache, BAR tracking lists, and RX failover buffering.

## Control Flow
USB completion code calls `carl9170_rx()`, which dispatches either stream parsing or direct parsing depending on `ar->fw.rx_stream`. Stream parsing validates `AR9170_RX_STREAM_TAG`, repairs clipped frames through `ar->rx_failover`, and feeds each payload to `__carl9170_rx()`. Direct parsing treats a leading six-word `0xffff` marker as firmware traps and otherwise treats the buffer as frame data.

Firmware traps are sequence-checked, then synchronous command replies complete `ar->cmd_wait`; asynchronous events update power-save state, schedule beacon updates, process TX completions, restart on watchdog or fatal firmware messages, or report firmware debug text. Frame data is split by MPDU status (`SINGLE`, `FIRST`, `MIDDLE`, `LAST`), reconstructs shared PLCP status for A-MPDUs, validates length/error bits, maps rates and flags, optionally adds PHY signal, and delivers copied SKBs through `ieee80211_rx()`.

## Dependencies
The file depends on Linux networking and mac80211 helpers, `carl9170.h`, `hw.h`, and `cmd.h`. It calls shared ath helper `ath_is_mybeacon()`, mac80211 APIs such as `ieee80211_rx()`, `ieee80211_check_tim()`, `ieee80211_find_ie`-style local parsing, and carl9170 TX/USB functions such as `carl9170_tx_process_status()`, `carl9170_update_beacon()`, `carl9170_ps_check()`, and `carl9170_restart()`.

## Integration Points
This file is the bridge from `usb.c` RX URB completions into mac80211 and into the command engine used by `usb.c` synchronous firmware commands. It integrates with `tx.c` through TX completion events and BAR/BA acknowledgement tracking. It also shares descriptor bit definitions with `wlan.h` and power-save state with the wider carl9170 driver.

## Risks
RX parsing is sensitive to firmware-provided lengths, stream tags, and aggregate ordering. Incorrect PLCP cache handling can corrupt all middle/last A-MPDU status. The command sequence counter restarts the device on missing responses, so false sequence errors can cause disruptive recovery. This source snapshot also contains apparent syntactic anomalies, including a duplicate `struct ieee80211_hdr *hdr = data;`, a duplicated `goto drop;`, and a repeated `break;`, which are build risks if not intentionally tolerated by the learning corpus.

## Test and Build Signals
Useful validation signals are successful compilation with carl9170 enabled, RX stream parsing under both `fw.rx_stream` modes, malformed stream recovery, command timeout/restart behavior, and mac80211 RX status correctness for CCK, OFDM, HT, FCS-fail, PLCP-fail, MMIC, and A-MPDU cases. Runtime counters `ar->rx_dropped`, firmware trap logs, and TX completion delivery are important smoke-test indicators.
