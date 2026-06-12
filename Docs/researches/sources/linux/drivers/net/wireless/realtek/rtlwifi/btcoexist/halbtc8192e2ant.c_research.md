# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8192e2ant.c

## Purpose

This file implements the RTL8192E two-antenna Bluetooth/Wi-Fi coexistence policy. It consumes BT C2H reports, Wi-Fi driver notifications, RSSI/counter state, and board/interface facts, then drives coexistence through firmware H2C commands, baseband/register programming, RF settings, aggregation controls, rate masks, and MIMO spatial-stream switching.

The implementation is stateful: file-local `coex_dm` stores the current and previous coexistence decisions, while `coex_sta` stores observed BT/Wi-Fi runtime status. Public `ex_btc8192e2ant_*` functions are the integration surface used by the common rtlwifi coexistence core.

## Important APIs and Data Structures

- Static state:
  - `glcoex_dm_8192e_2ant` / `coex_dm` records previous/current firmware mechanisms, software mechanisms, backup register values, algorithm choice, SS type, rate mask, and Wi-Fi channel H2C payload.
  - `glcoex_sta_8192e_2ant` / `coex_sta` records BT profiles, IPS/LPS state, BT priority counters, BT RSSI/retry state, BT info C2H history, inquiry/page state, and BT info extension flags.
- Exported entry points:
  - `ex_btc8192e2ant_init_hwconfig()` initializes PTA, mailbox, antenna, counter, register, and backup state.
  - `ex_btc8192e2ant_init_coex_dm()` resets coexistence mechanisms to a known baseline.
  - `ex_btc8192e2ant_ips_notify()`, `ex_btc8192e2ant_lps_notify()`, `ex_btc8192e2ant_scan_notify()`, `ex_btc8192e2ant_connect_notify()`, `ex_btc8192e2ant_media_status_notify()`, and `ex_btc8192e2ant_special_packet_notify()` handle Wi-Fi lifecycle events.
  - `ex_btc8192e2ant_bt_info_notify()` parses BT info reports and triggers the core coexistence run.
  - `ex_btc8192e2ant_periodical()` polls BT info/counters or reruns coexistence when auto-report mode reports Wi-Fi changes.
  - `ex_btc8192e2ant_display_coex_info()` dumps state and hardware registers to `seq_file`.
- Core helper groups:
  - RSSI hysteresis: `btc8192e2ant_bt_rssi_state()` and `btc8192e2ant_wifi_rssi_state()`.
  - Tx/Rx limiting: `btc8192e2ant_limited_tx()`, `btc8192e2ant_limited_rx()`, rate mask, ARFR, retry limit, and AMPDU max-time helpers.
  - Firmware controls: BT info query H2C `0x61`, PS-TDMA H2C `0x60`, BT power reduction H2C `0x62`, ignore-WLAN-active H2C `0x63`, DAC swing H2C `0x64`, Wi-Fi channel info H2C `0x66`, and BT auto-report H2C `0x68`.
  - Hardware/software mechanisms: coexistence table registers `0x6c0/0x6c4/0x6c8/0x6cc`, RF `0x1e`, AGC table writes through `0xc78`, DAC swing register `0x883`, SS switching registers `0xc04/0xd04/0x90c/0xe77/0xa07`.

## Control Flow

Initialization starts in `ex_btc8192e2ant_init_hwconfig()`, which calls `btc8192e2ant_init_hwconfig()` with backup enabled. The helper stores RF/register backups, configures antenna and PTA/mailbox registers, enables counters, sets the coexistence table, and enables BT clock behavior for Wi-Fi-disabled/suspend cases. `ex_btc8192e2ant_init_coex_dm()` then calls `btc8192e2ant_init_coex_dm()` to force PS-TDMA off, reset DAC swing and BT power reduction, set the default coexistence table, restore two spatial streams, and disable software mitigations.

BT reports enter through `ex_btc8192e2ant_bt_info_notify()`. It stores the report by source, extracts retry count, RSSI, and extension flags, optionally resends Wi-Fi channel information after BT reset, enables BT auto-report if needed, marks inquiry/page status, decodes BT profile bits into `coex_sta`, updates `btcoexist->bt_link_info`, derives `coex_dm->bt_status`, sets common busy/limited-DIG flags through `btc_set()`, and finally calls `btc8192e2ant_run_coexist_mechanism()`.

`btc8192e2ant_run_coexist_mechanism()` exits for manual control and IPS. It classifies the current profile combination in `btc8192e2ant_action_algorithm()`, handles inquiry/page as a priority exception, runs common connected/idle/non-connected actions in `btc8192e2ant_is_common_action()`, and otherwise dispatches to profile-specific action functions. Those actions choose SS type, rate/Rx aggregation limits, coexistence table type, PS-TDMA case, BT power reduction, firmware DAC level, RF shrink/AGC/DAC software mitigations, and dynamic TDMA duration adjustment based on BT RSSI, Wi-Fi RSSI, Wi-Fi bandwidth, BT retry count, and profile mix.

Wi-Fi media status sends channel/bandwidth information to BT via H2C `0x66`. IPS enter turns coexistence off; halt asks BT to ignore WLAN activity and sends disconnect channel info. Periodic processing either polls BT info and counters when auto-report is off, or reruns coexistence when Wi-Fi status or TDMA adjustment state changes under auto-report mode.

## Dependencies

- The file includes `halbt_precomp.h`, which supplies `struct btc_coexist`, register access callbacks, `btc_get()` / `btc_set()` selectors, debug macros, bit macros, BT/Wi-Fi notification constants, and shared link/board/stack structures.
- It depends on common rtlwifi debug and seq APIs through `rtl_dbg()` and `seq_printf()` / `seq_puts()`.
- Hardware behavior is encoded through Realtek register addresses and H2C command IDs. Correctness depends on firmware interpreting commands `0x60` through `0x68` and hardware honoring register writes.
- The policy relies on `btcoexist->adapter`, `btcoexist->bt_info`, `btcoexist->board_info`, `btcoexist->stack_info`, and `btcoexist->bt_link_info` being valid and synchronized by the caller.

## Integration Points

- Public `ex_btc8192e2ant_*` symbols are declared in the matching header and are expected to be selected by the chipset-specific rtlwifi coexistence dispatch.
- `btc_set()` updates common driver state such as BT disabled, BT traffic busy, limited DIG, Rx aggregation control, rate masks, MIMO power save, and low-power behavior.
- `btc_get()` queries current Wi-Fi state, including RSSI, scan/link/roam, busy, bandwidth, traffic direction, channel, 4-way progress, HS mode, and firmware/BT patch versions.
- `btc_fill_h2c()` is the firmware command bridge for BT info, PS-TDMA, power, WLAN activity, DAC swing, channel mask, and auto-report controls.
- `display_coex_info()` integrates with debugfs or a similar seq-file diagnostics path and also refreshes BT counters when auto-report is enabled.

## Risks

- The static global `coex_dm` and `coex_sta` make the implementation effectively single-instance; multiple adapters would share state unless the surrounding driver serializes or instantiates this file per device.
- BT info parsing copies `length` bytes into a fixed 10-byte per-source buffer without a local length cap. Safety depends on callers/firmware constraining `length`.
- Many policy decisions are magic register values and magic TDMA cases. Small edits can silently break RF coexistence, firmware expectations, or antenna routing.
- Some state machines use static local variables (`btc8192e2ant_tdma_duration_adjust()`, Wi-Fi status change detection, BT disable monitor), which persist across lifecycle transitions and can interact unexpectedly with reinitialization.
- `btc8192e2ant_dec_bt_pwr()` always writes the firmware command even when not forced; unlike other helpers, it does not return early on unchanged state.
- Spatial-stream switching rewrites rate masks and MIMO PS state. Incorrect SS state can degrade throughput or interfere with BT coexistence when Wi-Fi bandwidth or profile state changes quickly.

## Test and Build Signals

- Compile coverage should come from building the rtlwifi Realtek driver subtree with this chipset configuration enabled; this file depends on kernel types, macros, and callback selectors from the broader btcoexist code.
- Runtime validation signals are the `display_coex_info()` dump: current algorithm, SS type, BT status/RSSI/retry count, PS-TDMA bytes, coexistence table registers, rate mask, backup ARFR/retry/AMPDU values, and BT priority counters.
- Useful behavioral tests include BT inquiry/page, SCO/HID, A2DP, PAN, mixed profiles, 2.4 GHz connect/disconnect, HT20/HT40, scan/connect/DHCP paths, IPS/halt transitions, auto-report on/off, and Wi-Fi busy/idle TDMA adjustment.
- No standalone unit-test hooks are present; most confidence comes from kernel build checks plus hardware/firmware integration testing and debugfs state comparison before and after notifications.
