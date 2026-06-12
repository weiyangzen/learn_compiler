# Research: sources/linux/drivers/net/wireless/realtek/rtw89/mac.h

## Purpose

`mac.h` is the shared MAC-layer contract for the rtw89 driver. It defines register-memory constants, MAC/DMAC/CMAC selector enums, DLE/HFC quota structures, firmware C2H classes, SER error codes, and the generation dispatch table used by AX and BE implementations. Code outside the MAC implementation includes this header to call common MAC services without knowing whether the active chip uses AX or BE register layouts.

## Important APIs and Data Structures

The central abstraction is `struct rtw89_mac_gen_def`. It contains generation-specific constants such as `band1_offset`, indirect-access base, memory base table, port register layout, RX filter register, and feature control registers. It also supplies function pointers for system/TRX init, DLE/HFC configuration, firmware download, efuse parsing, scan offload, WoW MAC configuration, TX power register translation, scheduler control, error dumping, and beamforming association.

`struct rtw89_mac_size_set` groups many predefined HFC, WDE, PLE, and reserved quota layouts. Runtime code chooses from this table when initializing DLE/HFC memory sizing.

`struct rtw89_cpuio_ctrl`, `struct rtw89_mac_dle_dfi_ctrl`, `struct rtw89_mac_dle_dfi_quota`, and `struct rtw89_mac_dle_dfi_qempty` describe CPU queue and DLE debug/inspection operations. They are passed into implementation functions through the common MAC API.

The header declares the common exported MAC routines: power on/off, preinit/init, DLE/HFC init, VIF/port lifecycle, scheduler stop/resume, RX filter and RTS threshold updates, coexistence grant control, scan offload, efuse helpers, TX status/report helpers, and packet-drop/quota helpers.

Inline wrappers such as `rtw89_mac_check_mac_en()`, `rtw89_mac_cfg_ppdu_status()`, `rtw89_mac_cfg_phy_rpt()`, `rtw89_mac_set_edcca_mode()`, `rtw89_mac_cfg_plt()`, `rtw89_mac_get_plt_cnt()`, `rtw89_mac_bf_assoc()`, and `rtw89_mac_scan_offload()` dispatch through `rtwdev->chip->mac_def`.

## Control Flow

Callers generally enter through a common function or inline wrapper. The wrapper reads `rtwdev->chip->mac_def`, then either invokes the matching generation hook or returns early if the hook is optional. Register-address helpers normalize per-band and per-port access: `rtw89_mac_reg_by_idx()` adds the generation `band1_offset` for band 1, and the port helpers add the per-port stride before doing read/write operations.

Initialization-related flow is split between common routines declared here and generation hooks in the MAC definition. Common code can call `rtw89_mac_init()`, which then relies on the generation `sys_init`, `trx_init`, DLE/HFC, and firmware-download hooks.

The TX report inline flow assigns 4-bit firmware sequence numbers, tracks SKBs in `rtwdev->tx_rpt.skbs`, completes waiters first, then reports ACK/drop status to mac80211 with `ieee80211_tx_status_irqsafe()`.

## Dependencies

This header depends on `core.h`, `fw.h`, and `reg.h` for device state, firmware capability/state types, register constants, and bit masks. It also uses Linux/mac80211 types such as `struct ieee80211_vif`, `struct ieee80211_sta`, `struct sk_buff`, atomic counters, bit operations, and lock-guard helpers.

The generation dispatch assumes each chip's `struct rtw89_chip_info` provides a valid `mac_def`; missing non-optional hooks would become NULL calls. Optional wrappers explicitly check for NULL before calling.

## Integration Points

`mac_be.c` defines and exports `rtw89_mac_gen_be`; AX code defines `rtw89_mac_gen_ax`. Chip description files select one of these tables through `rtwdev->chip->mac_def`.

`mac80211.c` uses the declared MAC functions for VIF lifecycle, port updates, RX filters, AP stop, flush/drop, scan, WoW, scheduler, and beamforming. Firmware, CAM/security, coexistence, PHY, and HCI layers use the declarations and structures to coordinate register programming with firmware H2C/C2H state.

## Risks

The header encodes many hardware constants and register address assumptions; a wrong base address, mask, quota ID, or band offset can silently program the wrong block. The inline wrappers provide little validation beyond hook existence for optional operations.

`rtw89_mac_mem_base_addrs()` contains a chip-specific RTL8922D override for security CAM; future memory-map variants must be added carefully to avoid incorrect indirect memory dumps or CAM accesses.

TX report tracking uses a small firmware sequence space and intentionally drops an older SKB if a sequence slot is reused. If firmware reports are delayed, user-visible TX status may show drops even though the root cause is report starvation.

## Test and Build Signals

This file is a header, so the primary build signal is whether all including C files compile with the declared prototypes, enums, and inline wrappers. Good runtime signals include successful MAC init, DLE/HFC init, scan offload, WoW enter/exit, TX status delivery, and absence of SER dumps or DLE quota-loss warnings. Because many APIs are generation-dispatched, both AX and BE chip builds are needed to catch missing or mismatched hooks.
