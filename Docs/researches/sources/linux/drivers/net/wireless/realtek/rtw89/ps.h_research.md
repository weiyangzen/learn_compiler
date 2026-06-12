# Research: sources/linux/drivers/net/wireless/realtek/rtw89/ps.h

## Purpose

This header exposes the `rtw89` power-save interface used by the rest of the driver. It declares LPS, IPS, coexistence-triggered LPS control, P2P power-save handling, P2P NoA IE construction, one-shot NoA work management, and small helpers that enter or leave IPS based on mac80211 idle flags.

## Important APIs/Data Structures

- LPS APIs: `rtw89_enter_lps()`, `rtw89_leave_lps()`, `__rtw89_enter_ps_mode()`, `__rtw89_leave_ps_mode()`, and `rtw89_leave_ps_mode()`.
- IPS APIs: `rtw89_enter_ips()`, `rtw89_leave_ips()`, `rtw89_leave_ips_by_hwflags()`, and `rtw89_enter_ips_by_hwflags()`.
- Coexistence and recalculation APIs: `rtw89_set_coex_ctrl_lps()` and `rtw89_recalc_lps()`.
- P2P APIs: `rtw89_process_p2p_ps()`, `rtw89_p2p_disable_all_noa()`, `rtw89_p2p_noa_renew()`, `rtw89_p2p_noa_append()`, `rtw89_p2p_noa_fetch()`, `rtw89_p2p_noa_once_init()`, `rtw89_p2p_noa_once_deinit()`, and `rtw89_p2p_noa_once_recalc()`.
- The declared signatures depend on `struct rtw89_dev`, `struct rtw89_vif`, `struct rtw89_vif_link`, `struct ieee80211_bss_conf`, and `struct ieee80211_p2p_noa_desc`.

## Control Flow

- Most declarations are external entry points implemented in `ps.c`; callers use them directly to synchronize driver power state with interface and firmware state.
- `rtw89_leave_ips_by_hwflags()` reads `rtwdev->hw->conf.flags` and leaves IPS when mac80211 marks hardware idle.
- `rtw89_enter_ips_by_hwflags()` first rejects entry while `rtwdev->scanning` is true, then enters IPS only if `IEEE80211_CONF_IDLE` is set.
- P2P NoA helper declarations split construction of local NoA IE data from firmware programming and one-shot delayed-work management.

## Dependencies

- This header does not include other local headers directly, so it must be included from contexts where `struct rtw89_dev` and related mac80211 types are already declared or visible.
- The inline IPS helpers require `struct ieee80211_hw`, `IEEE80211_CONF_IDLE`, and `rtwdev->hw`/`rtwdev->scanning` fields.
- Implementations rely on `ps.c`, while callers rely on this header for prototypes and inline policy around idle-scanning interaction.

## Integration Points

- Driver interface management code uses LPS and IPS declarations to react to mac80211 power-save, idle, scan, and VIF lifecycle changes.
- Coexistence code can call `rtw89_set_coex_ctrl_lps()` to force LPS exit when Bluetooth coexistence policy needs WLAN active.
- P2P code paths use the NoA declarations to disable, update, append, fetch, initialize, deinitialize, and recalculate P2P absence windows.
- `ps.c` is the implementation partner for every non-inline declaration in this header.

## Risks

- The double-underscore PS mode APIs bypass the public `rtw89_leave_ps_mode()` lock assertion wrapper, so callers must already satisfy the required locking and state assumptions.
- Inline IPS helpers use mac80211 idle flags as policy. Calling them in scanning paths would be wrong, which is why entry explicitly checks `rtwdev->scanning`.
- Because this header does not include `core.h` itself, include-order or forward-declaration assumptions can break if it is pulled into a new compilation unit without the normal driver context.
- P2P NoA APIs expose mutable per-link state; callers must coordinate with the wiphy lock and RCU expectations enforced in `ps.c`.

## Test/Build Signals

- Build signal: new callers must compile with complete definitions for `rtw89_dev`, `ieee80211_hw`, and P2P/mac80211 structs before using the inline helpers.
- Runtime signal: idle transitions should call the IPS helpers without entering IPS during scans.
- Runtime signal: LPS/IPS/P2P behavior is verified through the implementation logs and firmware interactions described in `ps.c`; this header itself has no standalone runtime behavior beyond the two inline helpers.
