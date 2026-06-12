# Research: sources/linux/drivers/net/wireless/ath/ath11k/core.c

## Purpose
`core.c` is the central ath11k orchestration layer. It defines module parameters, hardware parameter tables, firmware and board-data loading, suspend/resume policy, SoC and pdev lifecycle, firmware start sequencing, crash recovery/reset flows, PM notifier handling, and base object allocation/freeing.

## Important APIs and data structures
- Module parameters include `debug_mask`, `crypto_mode`, `frame_mode`, and `ftm_mode`.
- `ath11k_hw_params[]` is the hardware capability matrix consumed by bus drivers after setting `ab->hw_rev`.
- Public lifecycle APIs include `ath11k_core_pre_init()`, `ath11k_core_init()`, `ath11k_core_qmi_firmware_ready()`, `ath11k_core_deinit()`, `ath11k_core_alloc()`, and `ath11k_core_free()`.
- Firmware/board helpers include `ath11k_core_firmware_request()`, `ath11k_core_fetch_bdf()`, `ath11k_core_fetch_regdb()`, and board-name creation helpers.
- Recovery and PM APIs include `ath11k_core_suspend()`, `ath11k_core_resume()`, `ath11k_core_pre_reconfigure_recovery()`, `ath11k_core_halt()`, and reset/restart work handlers.
- FW stats helpers initialize and free pdev/vdev/beacon stat lists.

## Control flow
Bus probe allocates `ath11k_base`, sets `hw_rev`, and calls `ath11k_core_pre_init()` to copy the matching hardware params and pre-initialize firmware state. `ath11k_core_init()` registers the PM notifier, initializes QMI/debugfs, powers up HIF, and waits for the QMI firmware-ready path. When QMI reports firmware ready, `ath11k_core_qmi_firmware_ready()` applies crypto/frame-mode flags, starts firmware, initializes CE pipes, allocates DP, starts HTC/HIF/WMI, waits for service/unified readiness, initializes REO and WMI commands, creates pdev resources, registers mac80211/thermal/spectral/CFR, and finally enables IRQs. Deinit reverses pdev/core/SoC setup, powers down HIF, destroys mac state, and unregisters PM notifications.

## Dependencies
This file depends broadly on Linux firmware, DMI/SMBIOS, OF, remoteproc-aware bus HIF operations, mac80211-facing ath11k MAC code, WMI/HTC/QMI/DP/HAL/CE, debugfs, thermal, spectral, WoW, CFR, coredump, and firmware-board TLV definitions. The hardware table references CE configs and many hardware ops/register tables defined elsewhere.

## Integration points
Bus-specific files such as `ahb.c` and PCI code call the core allocation/init/deinit APIs and provide HIF ops. `ce.c` is initialized during firmware-ready flow and cleaned during stop/recovery. `cfr.c`, spectral, thermal, debugfs, and mac80211 registration are pdev lifecycle children. `coredump.c` is scheduled through `ab->dump_work` and invoked during reset. Firmware loading integrates with device-tree `firmware-name`, calibration variant properties, SMBIOS BDF extension, and board/regdb files.

## Risks
Lifecycle ordering is the main risk: many subsystems have partial-initialization unwind paths and crash recovery paths that must stay symmetric. The hardware parameter table is large and easy to misconfigure, with fields affecting CE, DP rings, firmware paths, suspend, CFR, and bus behavior. Board-data selection has multiple fallbacks and string formats; incorrect names can prevent calibration load. Reset/recovery uses workqueues, completions, flags, and mac80211 restart interactions, making races possible during removal, suspend, or repeated crashes.

## Test/build signals
Build should cover all bus variants and optional features (`DEBUGFS`, `SPECTRAL`, `CFR`, `DEV_COREDUMP`, WoW). Runtime signals include hardware name logging from `ath11k_init_hw_params()`, successful firmware and board-data requests, WMI service/unified ready events, mac80211 registration, pdev debugfs creation, suspend/resume success for supported devices, and crash recovery completing `restart_completed`/`driver_recovery` without wedging radios.
