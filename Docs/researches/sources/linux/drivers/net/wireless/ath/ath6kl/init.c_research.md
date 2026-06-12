# Research: sources/linux/drivers/net/wireless/ath/ath6kl/init.c

## Purpose
`init.c` is the ath6kl hardware bring-up and teardown coordinator. It selects hardware parameters, fetches board/firmware/test images, programs target host-interest fields through BMI/diagnostic access, uploads firmware assets, starts HTC/WMI services, and provides restart/stop handling used by removal and recovery paths.

## Important APIs/Data Structures
- `hw_list[]` maps target versions to `struct ath6kl_hw` firmware names, load addresses, board-data addresses, RAM reservation sizes, UART pins, ref clocks, and hardware flags.
- `ath6kl_init_hw_params()` copies the matching `ath6kl_hw` entry into `ar->hw`.
- `ath6kl_init_fetch_firmwares()` fetches board data, optional test firmware, firmware API bundles (`fw-5.bin` down to `fw-2.bin` style names), and legacy API1 assets.
- `ath6kl_fetch_fw_apin()` parses ath6kl firmware IEs for images, version, capabilities, reserved RAM, patch address, board address, and max VIF count.
- `ath6kl_configure_target()` writes host-interest configuration such as HTC protocol version, interface modes, board extension reservation, mailbox block size, UART, and refclock.
- `ath6kl_init_hw_start()`, `ath6kl_init_hw_stop()`, and `ath6kl_init_hw_restart()` are the exported lifecycle entry points.
- `ath6kl_buf_alloc()`, `ath6kl_init_profile_info()`, and `ath6kl_init_control_info()` initialize shared buffers and VIF defaults used outside this file.

## Control Flow
Boot starts with hardware parameter selection and firmware fetch. `ath6kl_init_hw_start()` powers the HIF bus, configures host-interest flags, calls `ath6kl_init_upload()` to disable sleep, upload board/OTP/firmware/patch/testscript assets, restore sleep state, finishes BMI, waits for HTC target readiness, connects WMI control and four data services, starts HTC, waits for `WMI_READY`, validates ABI, publishes host WMI protocol info, and configures per-interface WLAN parameters.

Firmware fetch prefers board-specific data, then device-tree board-id fallback, then default board data. Testmode firmware can replace the normal image. Firmware API bundle parsing populates runtime capability bits and can override constants from `hw_list[]`; if all bundle attempts fail it falls back to API1 split files. Stop/restart paths stop HTC/HIF, reset BMI/power, clear WMI readiness, stop cfg80211 VIFs, and rebuild hardware state.

## Dependencies
This file depends on kernel firmware loading, device tree helpers, skb allocation, and ath6kl internal BMI, HIF, HTC, WMI, cfg80211, debug, and target-address APIs. It uses `target.h` host-interest offsets and register constants, `hif-ops.h` for bus power/scatter operations, and `htc-ops.h` for endpoint connection/start/stop.

## Integration Points
- Called by core initialization after target version discovery and before netdev/cfg80211 operation.
- Supplies HTC endpoint callbacks from `txrx.c`: `ath6kl_tx_complete()`, `ath6kl_rx()`, `ath6kl_rx_refill()`, `ath6kl_alloc_amsdu_rxbuf()`, and `ath6kl_tx_queue_full()`.
- Recovery uses `ath6kl_init_hw_restart()` to rebuild firmware state after errors.
- SDIO/USB transports provide the HIF operation table consumed by power, BMI, diagnostic, and scatter calls here.
- Firmware capability bits influence later cfg80211, tx/rx, USB pipe mapping, and netdev feature behavior.

## Risks
Firmware parsing and upload are tightly coupled to target address constants; a wrong firmware IE, hardware table entry, or board-data size can program invalid RAM. Error paths during start must unwind HTC scatter and HIF power consistently. `ath6kl_init_get_fwcaps()` has manual buffer truncation and indexes capability storage defensively but unusually. Restart assumes WMI/HTC state can be torn down and recreated without full device reprobe. Testmode and API fallback paths can leave previously fetched image pointers populated, so changes must preserve ownership and ordering.

## Test/Build Signals
Build coverage comes from compiling ath6kl with SDIO/USB and optional `CONFIG_OF`. Runtime signals include successful firmware request logs, `WMI_READY` before timeout, ABI match, HTC service endpoint mapping, and the first-boot firmware capability log. Failure signals include missing board/default firmware, invalid firmware magic/IE lengths, BMI write/read errors, HTC wait timeout, endpoint initialization failure, and `wmi is not ready` errors.
