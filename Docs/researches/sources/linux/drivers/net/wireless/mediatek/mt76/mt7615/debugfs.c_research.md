# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/debugfs.c

## Purpose
This file creates debugfs controls and diagnostic readers for the mt7615 family. It exposes register access, radar-pattern triggering, chip configuration, smart carrier sense, dual-band dual-concurrent toggling, firmware logging, runtime power management, AMPDU statistics, radio sensitivity/false CCA state, queue state, RF register access, reset testing, external MAC address table manipulation, and SDIO scheduler quotas.

## Important APIs/Data Structures
The main exported API is `mt7615_init_debugfs()`. It registers file operations and seqfiles under the mt76 debugfs directory. Important debugfs attributes include `fops_regval`, `fops_radar_pattern`, `fops_config`, `fops_scs`, `fops_pm`, `fops_pm_idle_timeout`, `fops_dbdc`, `fops_fw_debug`, `fops_reset_test`, `fops_rf_reg`, and `fops_ext_mac_addr`.

The file uses `DEFINE_DEBUGFS_ATTRIBUTE()` for scalar get/set controls and `DEFINE_SHOW_ATTRIBUTE()` for AMPDU stats. It uses `seq_file` readers for power-management stats, AMPDU ranges, radio state, hardware/driver queues, AC queues, and SDIO scheduler quota.

## Control Flow
`mt7615_init_debugfs()` first calls `mt76_register_debugfs_fops()` to create the base directory with register-value operations. It then adds common files and conditionally adds MT7615 radar controls, MT7663 chip-config support, and SDIO scheduler quota output.

Setters that touch firmware or hardware generally wait for MCU init and then acquire the driver mutex before sending MCU commands or touching registers. Runtime PM toggling checks firmware-offload support, rejects USB, avoids enabling PM when beaconing vifs are active, wakes the chip, changes `dev->pm.enable`, and schedules power-save work. DBDC toggling registers or unregisters the extended PHY. Firmware debug toggling sends `FW_LOG_2_HOST`.

The external MAC address file parses either `idx=mac` or `mac`, updates the MUAR mask, writes RMAC MAR registers, and clears an entry when an invalid Ethernet address is supplied.

## Dependencies
This file depends on `mt7615.h` plus debugfs, seq_file, user-copy, skb, mac80211, mt76 PM, MCU, and register helpers available through included headers. It calls into MAC (`mt7615_mac_set_scs`), MCU (`mt7615_mcu_rdd_send_pattern`, `mt7615_mcu_fw_log_2_host`, RF access), PHY registration, queue helpers, and Connac PM helpers.

## Integration Points
Debugfs is initialized from device setup after the common mt7615 state exists. It surfaces internal state from `struct mt7615_dev`, `struct mt7615_phy`, mt76 queues, SDIO scheduling state, and firmware offload state to developers and testers. Several controls directly drive firmware commands used by DFS, PM, and chip configuration paths.

## Risks
Debugfs write paths can change live hardware state, so missing MCU readiness checks or mutex coverage could race with normal driver operation. Runtime PM toggling is intentionally constrained by beaconing vifs; bypassing that would risk sleeping while AP/GO behavior is active. External MAC address parsing accepts user input and must preserve bounds for indexes and buffer sizes. The file grants unsafe direct RF/register access, so it is diagnostic-only and not a stable user API.

## Test/Build Signals
Build signals include successful compilation with debugfs and no missing file-operation symbols. Runtime signals include the expected debugfs files appearing, register reads/writes working under the driver mutex, PM stats changing over time, AMPDU/radio/queue seqfiles rendering without crashes, RF register access returning values, and conditional files appearing only for MT7615, MT7663, or SDIO devices as intended.
