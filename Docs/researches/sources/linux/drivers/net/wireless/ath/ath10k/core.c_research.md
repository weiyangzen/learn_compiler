# Research: sources/linux/drivers/net/wireless/ath/ath10k/core.c

## Purpose

`core.c` is the central ath10k device lifecycle and firmware bootstrap implementation. It maps detected hardware to `ath10k_hw_params`, fetches firmware/board/calibration assets, configures the target through BMI/WMI/HTC/HTT/HIF layers, starts and stops firmware, registers mac80211-facing facilities, and coordinates firmware crash recovery. It also owns module parameters for debug, crypto mode, frame mode, UART printing, OTP handling, firmware diagnostic logs, and coredump content selection.

## Important APIs and Data Structures

- Module parameters exported here include `ath10k_debug_mask`, `ath10k_frame_mode`, and `ath10k_coredump_mask`; these feed debug output, datapath framing, and crash dump TLV selection.
- `ath10k_hw_params_list` is the hardware capability table for QCA988x/QCA6174/QCA99x0/QCA9984/QCA9888/QCA4019/WCN3990 variants. Entries provide firmware directory and sizes, operation tables, rx descriptor ops, queue/ring limits, crypto counts, DMA quirks, and feature workarounds.
- Public lifecycle APIs exported from this file include `ath10k_core_create()`, `ath10k_core_destroy()`, `ath10k_core_register()`, `ath10k_core_unregister()`, `ath10k_core_start()`, `ath10k_core_stop()`, `ath10k_core_start_recovery()`, `ath10k_core_fetch_firmware_api_n()`, `ath10k_core_fetch_board_file()`, `ath10k_core_check_dt()`, `ath10k_core_free_board_files()`, `ath10k_core_napi_enable()`, and `ath10k_core_napi_sync_disable()`.
- Firmware parsing is centered on `struct ath10k_fw_file` and TLV IDs such as firmware version, feature bitmap, firmware image, OTP image, WMI op version, HTT op version, and code swap image.
- Board data selection uses API 2 board files with board-name IEs and API 1 fallback files. Board names are built from bus, BMI/QMI IDs, PCI IDs, optional chip ID, and optional calibration variant from SMBIOS or Device Tree.
- Calibration mode state is stored in `ar->cal_mode`; the code tries pre-calibration and calibration sources from nvmem, firmware files, Device Tree properties, HIF EEPROM, and OTP.
- Recovery state uses `ar->state`, `ATH10K_FLAG_CRASH_FLUSH`, `ar->pending_recovery`, `ar->fail_cont_count`, `driver_recovery`, `restart_work`, and `recovery_check_work`.

## Control Flow

Device allocation starts in `ath10k_core_create()`: mac80211 private state is allocated, hardware register/value tables are selected by `hw_rev`, completions/workqueues/locks/lists/queues are initialized, a dummy NAPI netdev is allocated, then coredump and debug storage are created. Destruction reverses those allocations and tears down WMI/HTT/mac resources.

Registration is asynchronous. `ath10k_core_register()` stores bus parameters and queues `ath10k_core_register_work()`. That worker enables peer stats by default, probes firmware with `ath10k_core_probe_fw()`, registers mac80211, coredump, debugfs, spectral, thermal, and LED facilities, then sets `ATH10K_FLAG_CORE_REGISTERED`. Unregistration cancels the worker, unregisters runtime facilities in dependency order, frees firmware/board files, and unregisters debugfs.

Firmware probing powers up HIF, reads target info using bus-specific BMI/HIF helpers, initializes hardware parameters, fetches firmware files, copies the firmware version into wiphy, optionally downloads pre-calibration data and reads board IDs from OTP, gathers SMBIOS/DT board variants, fetches board data, derives firmware capability limits, initializes code swap segments, briefly starts firmware with `ath10k_core_start()`, prints boot info, stops firmware, and powers down.

`ath10k_core_start()` assumes `conf_mutex` is held. For BMI-loaded firmware it starts BMI, may enable PLL, configures target host-interest values, downloads calibration, handles skip-clock-init, downloads firmware, configures UART, and handles SDIO-specific flags. It then initializes HTC, completes BMI, attaches WMI and initializes HTT, allocates TX/RX resources, starts HIF, connects HTC/HTT/WMI, waits for service/unified ready events, applies extended resource config, sends WMI init, sets base MAC, optionally resets broken RX filters through a dummy vdev, refills HTT RX rings, initializes vdev maps, starts debug controls, configures firmware diagnostic logs, and starts LEDs. Error labels unwind HIF, HTT RX/TX, and WMI in reverse order.

`ath10k_core_stop()` stops debug, tries to suspend firmware unless already restarting/UTF, stops HIF, stops HTT TX, frees HTT RX, detaches WMI, and invalidates BMI-derived IDs. Recovery goes through `ath10k_core_start_recovery()`, `ath10k_core_recovery_check_work()`, and `ath10k_core_restart()`: the code limits repeated failures, serializes concurrent recovery requests, flushes waiters/completions/queues, transitions state, invokes `ath10k_halt()` and `ieee80211_restart_hw()` for an ON device, and submits a devcoredump after the restart attempt.

## Dependencies

This file is tightly coupled to other ath10k layers: `mac.h` for mac80211 creation/registration and restart helpers, `hif.h` for bus power/diag/start/stop operations, `bmi.h` for bootloader memory/register access and OTP execution, `htc.h` for target control, `wmi.h` and `wmi-ops.h` for firmware commands/events, `htt.h` for datapath setup, `debug.h`, `coredump.h`, `testmode.h`, `leds.h`, `thermal.h`, and spectral support. Kernel dependencies include firmware loading, Device Tree, firmware properties, DMI/SMBIOS, nvmem, PM QoS, workqueues, completions, locks, and module parameter infrastructure.

## Integration Points

- Bus-specific probe modules call `ath10k_core_create()`, populate IDs and bus ops, then call `ath10k_core_register()` with `ath10k_bus_params`.
- mac80211 integration depends on `ath10k_mac_register()` after firmware probing has discovered capabilities; runtime start/stop later reuses `ath10k_core_start()` and `ath10k_core_stop()`.
- Firmware files are resolved under the hardware-specific firmware directory selected from `ath10k_hw_params_list`; board and calibration data are passed to firmware through BMI host-interest addresses and memory writes.
- Debug and coredump modules consume state initialized here: debug prints firmware/board/boot info, coredump registration depends on target version and hardware layout, and crash recovery calls `ath10k_coredump_submit()`.
- Device Tree and SMBIOS integration provide board-data variants and Bluetooth coexistence/calibration controls.
- `ath10k_core_copy_target_iram()` integrates coredump memory layout with WMI host memory chunks to preserve IRAM for crash recovery.

## Risks

- The startup path is long and order-sensitive; missing an unwind step can leave HIF/HTT/WMI resources active or leak firmware allocations.
- Firmware and board TLV parsing trusts alignment and length checks; malformed firmware must be rejected early to avoid out-of-bounds metadata pointers.
- Hardware parameter selection requires bus, target version, and device ID to match. New hardware variants can fail probe or inherit wrong quirks if the table is incomplete.
- Calibration fallback ordering has subtle behavior. A source returning `-EPROBE_DEFER` must stop probing, while optional missing sources should fall through.
- Recovery work spans multiple workqueues, completions, mutexes, and mac80211 callbacks. Deadlock avoidance depends on not cancelling certain work while holding `conf_mutex`.
- Module parameters such as software crypto, raw frame mode, skip OTP, UART printing, and coredump mask can materially change boot and recovery behavior.
- `ath10k_core_start()` has special handling for `ATH10K_FW_FEATURE_NON_BMI`; code added to the start path must not assume BMI-loaded firmware.

## Test and Build Signals

- Build coverage should include `CONFIG_ATH10K`, multiple bus drivers, `CONFIG_ATH10K_DEBUGFS`, `CONFIG_DEV_COREDUMP`, `CONFIG_NL80211_TESTMODE`, and Device Tree/nvmem-enabled configurations.
- Probe logs from `ath10k_debug_print_hwfw_info()`, `ath10k_debug_print_board_info()`, and `ath10k_debug_print_boot_info()` are primary runtime signals for firmware API selection, board API selection, feature bits, calibration mode, HTT/WMI op versions, and raw/HW crypto mode.
- Firmware asset tests should exercise missing firmware, invalid firmware magic, missing FW image IE, API fallback, board-2 API matching, board.bin fallback, variant names, and calibration fallbacks.
- Runtime validation should cover firmware start/stop, suspend completion, dummy vdev RX filter reset, HTT RX ring refill, debug start, LED start, and bus-specific SDIO/non-BMI branches.
- Recovery tests should simulate firmware crashes, verify queue/completion flushing, coredump submission, mac80211 restart, and the maximum consecutive failure wedge path.
