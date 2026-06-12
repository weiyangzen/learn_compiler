# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/fw.c

## Purpose
`fw.c` implements host-to-controller firmware commands for RTL8723BE. It serializes H2C mailbox writes, sends power-save and media-status commands, downloads reserved-page packets used by firmware power save, and programs P2P power-save offload state.

## Important APIs/data structures
- `rtl8723be_fill_h2c_cmd` is the public H2C command wrapper; `_rtl8723be_fill_h2c_command` performs mailbox selection and MMIO writes.
- `rtl8723be_set_fw_pwrmode_cmd` builds the 7-byte power-mode command, incorporating smart PS, awake interval, RPWM state, and BT coexistence overrides.
- `rtl8723be_set_fw_media_status_rpt_cmd` reports connect/disconnect state.
- `reserved_page_packet` is a 1024-byte static template containing beacon, PS-Poll, null data, probe response, QoS null, and BT QoS null frames in 128-byte pages.
- `rtl8723be_set_fw_rsvdpagepkt` patches MAC/BSSID/AID into reserved frames, sends them with `rtl_cmd_send_packet`, and reports page locations through `H2C_8723B_RSVDPAGE`.
- `rtl8723be_set_p2p_ps_offload_cmd` programs CTWindow/NoA registers and sends the firmware offload structure.

## Control flow
H2C sending waits for any in-progress command under `h2c_lock`, chooses the current HME box, polls `REG_HMETFR` until firmware clears that box, writes normal and extended mailbox bytes depending on command length, advances `last_hmeboxnum`, and releases the in-progress flag. Higher-level commands populate small buffers with macros from `fw.h` before calling the H2C wrapper.

Reserved-page setup updates frame headers from current mac80211 state, allocates an skb for the whole reserved-page template, submits it through the command TX path, and only sends page-location H2C data if the packet submission succeeds. P2P offload handles disable/enable/scan/scan-done states and writes NoA hardware registers before notifying firmware.

## Dependencies
The file depends on rtlwifi core/base/PCI helpers, `reg.h`, `def.h`, `fw.h`, and shared RTL8723 firmware helpers. It uses MMIO accessors, `rtl_cmd_send_packet`, Linux skb allocation, mac80211 MAC/BSSID state, BT coexistence ops, P2P PS structures, and H2C command IDs/macros from `fw.h`.

## Integration points
`hw.c` routes `HW_VAR_H2C_FW_PWRMODE`, join-BSS reporting, keep-alive, P2P PS offload, and reserved-page download into this file. `dm.c` sends RSSI reports through `rtl8723be_fill_h2c_cmd`. Rate-control code in `hw.c` uses the same mailbox path for `H2C_8723B_RA_MASK`.

## Risks
Mailbox polling uses bounded busy waits; firmware that never clears boxes drops commands after timeout. Command lengths outside 1-7 bytes are rejected by the switch. The reserved-page packet is a static template mutated in place, so concurrent or repeated callers must rely on higher-level serialization. `rtl8723be_set_fw_rsvdpagepkt` ignores its `b_dl_finished` parameter, suggesting either legacy API shape or incomplete behavior.

## Test/build signals
Build success requires mailbox register definitions and shared firmware helpers. Runtime signals include firmware-ready gating warnings not firing, successful H2C debug traces, LPS entry/exit working, reserved pages downloaded after association, P2P NoA/CTWindow behavior, and stable operation with BT coexistence power-save overrides.
