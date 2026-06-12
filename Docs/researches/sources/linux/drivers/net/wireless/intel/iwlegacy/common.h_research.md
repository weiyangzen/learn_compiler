# Research: sources/linux/drivers/net/wireless/intel/iwlegacy/common.h

## Purpose
This header is the central contract for the iwlegacy 3945/4965 driver family. It defines shared driver state, hardware/firmware capability descriptions, EEPROM layout, DMA queue structures, command wrappers, station/rate-scaling state, inline register helpers, debug controls, and prototypes used by the core and hardware-specific iwlegacy source files.

## Important APIs/Data Structures
- `struct il_priv` is the primary device state object. It ties together mac80211 state, PCI/MMIO state, firmware images, RX/TX queues, station table, locks, work items, timers, power state, calibration state, EEPROM/NVM data, debugfs fields, and hardware-specific 3945/4965 union members.
- `struct il_cfg`, `struct il_ops`, and `struct il_hw_params` describe per-device firmware names, EEPROM/regulatory bands, hardware limits, callbacks, queue limits, calibration behavior, power/LED policy, and command/RXON operations.
- Queue and DMA abstractions include `struct il_queue`, `struct il_tx_queue`, `struct il_rx_queue`, `struct il_tfd`, `struct il_tfd_tb`, `struct il_rx_buf`, and `struct il_rb_status`.
- Firmware command wrappers include `struct il_host_cmd`, `struct il_cmd_meta`, `struct il_device_cmd`, and `struct il_device_cmd_huge`.
- EEPROM/regulatory structures include `struct il_eeprom_channel`, `struct il_eeprom_calib_measure`, `struct il_eeprom_calib_ch_info`, `struct il_eeprom_calib_subband_info`, `struct il_eeprom_calib_info`, and `struct il_channel_info`.
- Rate and aggregation state is represented by `struct il_rate_info`, `struct il3945_rate_info`, `struct il_ht_agg`, `struct il_tid_data`, `struct il_scale_tbl_info`, `struct il_lq_sta`, and `struct il_station_priv`.
- Inline APIs wrap common state transitions and hardware access: `il_is_ready()`, `il_is_alive()`, `il_is_rfkill()`, `il_commit_rxon()`, `il_send_rxon_assoc()`, `il_rd()`, `il_wr()`, `_il_rd_prph()`, `_il_wr_prph()`, `il_set_bits_prph()`, `il_stop_queue()`, and `il_wake_queue()`.

## Control Flow
The header itself has no top-level runtime control flow, but it defines the expected driver flow. Probe/setup code fills `il_priv`, selects an `il_cfg`, initializes EEPROM/channel maps, loads firmware descriptors, allocates RX/TX queues, and installs operation callbacks. Runtime paths use status bits such as `S_INIT`, `S_ALIVE`, `S_READY`, `S_SCANNING`, `S_RFKILL`, and `S_FW_ERROR` to gate command submission, scanning, RX/TX, interrupt handling, power management, and recovery. Register helpers acquire `reg_lock`, request NIC access through `CSR_GP_CNTRL_REG_FLAG_MAC_ACCESS_REQ`, access CSR/HBUS/peripheral registers, and release access.

## Dependencies
- Linux kernel headers for PCI, interrupts, LEDs, wait queues, I/O access, DMA, spinlocks, mutexes, workqueues, timers, and pages.
- mac80211/cfg80211 types such as `ieee80211_hw`, `ieee80211_vif`, `ieee80211_sta`, `ieee80211_channel`, `ieee80211_supported_band`, and `nl80211_band`.
- Local iwlegacy headers `commands.h`, `csr.h`, and `prph.h` supply firmware command formats and register definitions.
- Conditional build symbols `CONFIG_IWL3945`, `CONFIG_IWL4965`, `CONFIG_IWLEGACY_DEBUG`, and `CONFIG_IWLEGACY_DEBUGFS` control hardware-specific fields and diagnostics.

## Integration Points
- Hardware-specific files plug into `struct il_ops` and `struct il_cfg`, while common code consumes these callbacks through wrappers such as `il_commit_rxon()` and `il_send_rxon_assoc()`.
- mac80211 integration is declared through callback prototypes such as `il_mac_config()`, `il_mac_add_interface()`, `il_mac_hw_scan()`, `il_mac_bss_info_changed()`, and station/rate-control helpers.
- Firmware integration is expressed through host-command APIs, ucode image descriptors, alive response storage, RX notification handlers, and command reclaim rules in `il_need_reclaim()`.
- Debug integration is provided through debug-level masks, `IL_DBG`/`D_*` macros, optional `struct il_debugfs_ops`, and exported debugfs registration prototypes.
- Hardware access uses CSR definitions from `csr.h` and peripheral scheduler/BSM definitions from `prph.h`.

## Risks
- `struct il_priv` is broad shared state; changes to layout or locking expectations can affect interrupt, workqueue, TX/RX, station, firmware, and debug paths.
- Many queue helpers assume power-of-two queue sizes; violating this breaks wrap arithmetic.
- Direct MMIO/peripheral helpers require correct NIC-access sequencing and `reg_lock` usage; wrong access paths can race power transitions or sleep states.
- Firmware command sizes and "huge" command slot handling are tightly coupled to queue memory layout.
- Regulatory and EEPROM constants encode hardware/legal constraints; incorrect flags can lead to unsupported channels, invalid TX power, or firmware errors.

## Test/Build Signals
- Build coverage should include both `CONFIG_IWL3945` and `CONFIG_IWL4965` where available, plus `CONFIG_IWLEGACY_DEBUG` and `CONFIG_IWLEGACY_DEBUGFS` to exercise optional fields and macros.
- Useful runtime signals are successful firmware load, `S_ALIVE`/`S_READY` transitions, RX/TX queue activity, scan completion, association, and clean recovery from RF-kill or firmware reset.
- Compiler warnings around packed command structures, callback signatures, or missing prototypes are high-signal because this header is consumed across the iwlegacy subsystem.
