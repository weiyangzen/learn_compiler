# Research: sources/linux/drivers/net/wireless/realtek/rtw89/mac_be.c

## Purpose

`mac_be.c` implements the BE-generation MAC backend for rtw89 chips such as RTL8922A/RTL8922D. It provides BE register maps, BE-specific init sequences, DLE/HFC configuration, firmware-download controls, DBCC band1 bring-up/teardown, coexistence grant programming, PHY report/PPDU status control, beamforming response setup, WoW MAC programming, and BE error diagnostics.

## Important APIs and Data Structures

The main exported object is `const struct rtw89_mac_gen_def rtw89_mac_gen_be`. It binds BE constants and function pointers consumed through `mac.h`: memory base table, port registers, MU-GID registers, feature-control register definitions, init hooks, DLE/HFC hooks, firmware-download hooks, efuse hooks, scan-offload hooks, WoW hook, TX power register translation, and error dump hooks.

Static tables include `rtw89_mac_mem_base_addrs_be`, `rtw89_port_base_be`, and `rtw89_mac_mu_gid_addr_be`. These are the BE memory and register-layout data used by common MAC code.

Exported BE helper symbols include `rtw89_mac_cfg_gnt_v2()`, `rtw89_mac_cfg_gnt_v3()`, `rtw89_mac_cfg_ctrl_path_v2()`, `rtw89_mac_stop_sch_tx_v2()`, `rtw89_mac_resume_sch_tx_v2()`, and `rtw89_mac_cfg_phy_rpt_be()`.

Important internal helpers cover HFC (`hfc_get_mix_info_be`, `hfc_mix_cfg_be`, `hfc_h2c_cfg_be`, `hfc_func_en_be`), DLE (`dle_mix_cfg_be`, `chk_dle_rdy_be`, quota programming, buffer request, CPU queue operations), power/firmware (`rtw89_mac_reset_pwr_state_be`, `rtw89_mac_disable_cpu_be`, `wcpu_on`, `fwdl_get_status_be`), DMAC/CMAC init, DBCC, beamforming, and SER diagnostics.

## Control Flow

System enable starts with `sys_init_be()`, which enables DMAC functions, shared CMAC functions, CMAC0 power, CMAC0 functions, and chip functions. `mac_func_en_be()` re-enables DMAC/shared functions and restores CMAC0/CMAC1 function state based on hardware reset-enable bits.

TRX initialization enters `trx_init_be()`. It initializes DMAC through `dmac_init_be()`, initializes CMAC0 through `cmac_init_be()`, enables DBCC/band1 if the quota mode requires it, enables DMAC/CMAC interrupt masks, enables SER error masks, and configures host release reports. `dmac_init_be()` sequences DLE init, preload, HFC init, station scheduler, MPDU processing, security engine, TX packet control, and MLO table initialization. `cmac_init_be()` sequences scheduler, address CAM, RX filters, NAV/spatial reuse/TMAC/TRX protocol/RMAC/response packet control/common/PTCL/CMAC DMA setup.

DBCC enable waits for CMAC0 TX idle, changes DLE quota, initializes band1 preload, powers/enables CMAC1, initializes CMAC1, enables BB1, and enables CMAC1 IMR. Disable reverses BB1, CMAC1 function/power, and quota changes, with firmware notification if firmware is ready.

Firmware download support sets CPU download-enable bits, resets/starts WCPU with a boot reason, maps BE firmware status fields to common `RTW89_FWDL_*` states, and polls H2C/download path-ready bits.

DLE/HFC flow programs page sizes, start bounds, free page counts, quota registers, and flow-control thresholds. Polling helpers wait for WDE/PLE readiness, buffer allocation completion, CPU queue operation completion, and quota available-page updates.

Error flow is diagnostic: BE hooks dump quota-lost details, DLE queue state, dispatcher registers, DMAC status via common code, CMAC0/CMAC1 status by top-level error bits, HCI error status, and optional L0-to-L1 data.

## Dependencies

This file includes only `debug.h`, `efuse.h`, `fw.h`, `mac.h`, and `reg.h`, but through those headers it depends on rtw89 device/chip state, firmware status helpers, efuse parsers, BE register definitions, bit masks, and Linux polling helpers. It uses `rtwdev->chip` extensively for chip ID, HCI type, IMR tables, RRSR configuration, queue-empty group layout, and BE-vs-variant behavior.

The implementation calls common MAC helpers declared in `mac.h` such as `rtw89_mac_dle_init()`, `rtw89_mac_hfc_init()`, `rtw89_mac_dle_quota_change()`, `rtw89_mac_get_dle_rsvd_qt_cfg()`, `rtw89_mac_dle_dfi_*()`, and `rtw89_mac_cfg_ppdu_status()`. It also integrates firmware helpers such as DBCC notification and BE scan-offload/efuse functions.

## Integration Points

`rtw89_mac_gen_be` is selected by BE chip descriptors and then called indirectly from common MAC code and mac80211 paths. HCI code uses the BE grant/control-path exports for coexistence and PTA control. PHY and rate-control paths use BE PPDU/PHY report controls and TX power CR translation. WoW uses `rtw89_wow_config_mac_be()` to stop host RX, alter filters, drain CPU IO RX, and toggle PPDU status.

Beamforming integration occurs through the generation `bf_assoc` hook: on association, BE code checks station beamformer capability and configures BFee response options, CSI parameters, and CSI RRSC maps.

## Risks

Most functions write hardware registers directly, so chip-ID conditionals are critical. RTL8922A and RTL8922D diverge in DLE/HFC fields, preload sizing, scheduler behavior, security CAM base handling in the header, PTA grant registers, and response/EDCCA behavior.

Polling timeouts are major failure points: power reset, DLE readiness, address CAM reset, MLO table init, WCPU path readiness, CPU queue ops, BACAM reset, TX idle, and quota updates all return errors after polling. A timeout usually means hardware state is inconsistent and later init should not continue.

DLE page-size validation rejects unsupported WDE 256-byte pages and PLE 64-byte pages. Incorrect quota tables or page-size inputs can fail init or starve RX/TX queues.

DBCC transitions touch TX idle, quotas, CMAC power/function, BB1, firmware notification, and IMR state. Partial failure can leave band1 partially enabled or disabled.

WoW resume path appears to set `R_BE_RX_FLTR_OPT` with `R_BE_RX_FLTR_OPT` as the bit mask/value in one call; that deserves attention in functional testing because it may be intentional register-specific shorthand or an incorrect constant use.

## Test and Build Signals

Build signals include successful linkage of `rtw89_mac_gen_be` and the exported BE helper symbols, plus no prototype mismatch with `struct rtw89_mac_gen_def`. Runtime bring-up should show successful `sys_init_be()` and `trx_init_be()` completion, no `[ERR]` logs from DLE/HFC/DMAC/CMAC init stages, firmware download reaching ready states, and valid scan/WoW behavior through the BE hooks.

Important hardware test signals include successful CMAC0 and optional CMAC1 operation, DBCC enable/disable, TX scheduler stop/resume, PHY report and PPDU status toggling, coexistence grant control on both v2 and v3 register layouts, beamforming association with CSI setup, and SER dump usefulness when injected or observed errors occur.
