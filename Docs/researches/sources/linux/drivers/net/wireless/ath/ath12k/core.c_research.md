# Research: sources/linux/drivers/net/wireless/ath/ath12k/core.c

## Purpose

`core.c` is the central ath12k device lifecycle implementation. It owns module parameters, firmware/board-data loading, suspend and resume, SoC and pdev creation, firmware-ready startup, hardware group creation for single-device and inter-device MLO, firmware crash recovery, coredump triggering, rfkill, 11d country updates, and base allocation/freeing.

## Important APIs and Data Structures

Exported entry points include `ath12k_core_alloc()`, `ath12k_core_free()`, `ath12k_core_pre_init()`, `ath12k_core_init()`, `ath12k_core_deinit()`, `ath12k_core_qmi_firmware_ready()`, suspend/resume helpers, firmware request and board-data fetch helpers, hardware group cleanup/unassign, station/peer capacity helpers, firmware stats helpers, reserved-memory lookup, and memory-mode selection.

Important state is stored in `struct ath12k_base`, `struct ath12k_hw_group`, `struct ath12k_hw`, `struct ath12k`, `struct ath12k_board_data`, and the static `ath12k_hw_group_list`. Module parameters `ath12k_debug_mask` and `ath12k_ftm_mode` influence logging and firmware mode.

## Control Flow

Allocation in `ath12k_core_alloc()` creates workqueues, completions, locks, timers, and work items. `ath12k_core_init()` registers a panic notifier, assigns the base to a hardware group, and once all group members are probed calls `ath12k_core_hw_group_create()`. Group creation powers up each SoC via QMI/HIF/debugfs setup.

QMI later calls `ath12k_core_qmi_firmware_ready()`. That starts firmware, initializes CE pipes, initializes common DP, starts WMI/HTC/HIF/HTT, waits for firmware service and unified-ready events, performs REO setup and WMI init, attaches the base to its group, and either starts the whole hardware group or triggers the next partner device. Hardware group start allocates/registers mac80211 objects, sets up MLO if supported, creates pdev resources, enables IRQs, and configures rfkill.

Firmware files are requested through `ath12k_core_firmware_request()`. Board data fetch first tries board-2.bin API records by exact board name, then fallback board name, then legacy board.bin. Regulatory DB fetch similarly tries board API records and falls back to regdb.

Recovery starts in `ath12k_core_reset()`, which rate-limits repeated failures, collects a coredump, drains/halts runtime state, disables IRQs, powers down HIF, waits for all group members, resets MLO memory, and powers devices back up. `ath12k_core_restart()` reinitializes HAL/DP/core state and restarts mac80211 hardware after all group members are ready.

## Dependencies

This file depends heavily on QMI, WMI, HTC, HIF, HAL, DP TX/RX/common, mac80211, ACPI, DMI, OF graph/device-tree, firmware loader, debugfs, thermal, peer tables, coredump, and Linux workqueue/completion/lock primitives. It uses `core.h` for all primary structures and many helpers.

## Integration Points

Bus drivers allocate and initialize `ath12k_base` instances through the core APIs. QMI uses `ath12k_core_qmi_firmware_ready()` as the firmware-ready handoff. mac80211 registration is driven by hardware group start/stop. Debugfs directories are created during SoC and pdev creation. Coredump is integrated into reset. ACPI and DMI can influence board-data variant, regulatory country, rfkill, and DSM behavior. Device-tree WSI graph data determines multi-device grouping.

## Risks

The startup path spans many subsystems and has several partial-failure unwind paths; incorrect ordering can leave WMI, HIF, DP, CE, debugfs, or group references inconsistent. Hardware group logic is concurrency-sensitive and guarded by both global and per-group mutexes. Recovery depends on `num_started` reference accounting across partner devices; a missed ref put can block group reset. Firmware board-data parsing is ABI-sensitive and rejects malformed lengths, but wrong names can silently fall through to legacy data. Repeated reset suppression can leave a device unrecovered after continuous failures. `ath12k_core_halt()` resets several per-radio structures and must stay aligned with mac80211 state transitions.

## Test and Build Signals

Build coverage requires almost the full ath12k stack. Runtime signals include successful probe, firmware-ready completion, mac80211 registration, debugfs creation, suspend/resume, rfkill operation, regulatory update, board/regdb fetch logs, and crash recovery. Useful tests include single-device boot, multi-device DT group boot, MLO-capable and non-MLO firmware paths, firmware assert through debugfs, suspend/resume with hardware off, low-memory profile selection, board-2.bin matching, and teardown after partial probe failure.
