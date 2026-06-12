# Research: sources/linux/drivers/net/wireless/intel/iwlegacy/common.c

## Purpose

`common.c` implements shared iwlegacy runtime support for Intel 3945 and 4965 devices. It provides exported helpers for register access, host command submission, LEDs, EEPROM/channel initialization, power management, scanning, station lifecycle, link-quality commands, RX/TX DMA queues, RXON configuration, APM, mac80211 callbacks, watchdogs, suspend/resume support, interrupt handling, and TX protection. It is the common glue between mac80211, PCI/DMA hardware, firmware command ABI definitions, and hardware-specific operations supplied through `il->ops` and `il->cfg`.

## Important APIs and Data Structures

- Register helpers: `_il_poll_bit`, `il_poll_bit`, `il_set_bit`, `il_clear_bit`, `_il_grab_nic_access`, `il_rd_prph`, `il_wr_prph`, `il_read_targ_mem`, and `il_write_targ_mem` serialize MMIO/peripheral access with `reg_lock` and manage NIC wake/access handshakes.
- Command submission: `il_send_cmd_sync`, `il_send_cmd`, `il_send_cmd_pdu`, `il_send_cmd_pdu_async`, `il_enqueue_hcmd`, and `il_tx_cmd_complete` manage command queue entries, DMA mapping, synchronous wait state, callbacks, reply pages, and command reclamation.
- EEPROM/channel APIs: `il_eeprom_init`, `il_eeprom_query_addr`, `il_eeprom_query16`, `il_init_channel_map`, `il_free_channel_map`, and `il_get_channel_info` read EEPROM, validate signatures, build regulatory channel metadata, and attach HT40 extension flags.
- Power and scan APIs: `il_power_update_mode`, `il_power_initialize`, `il_scan_cancel`, `il_scan_cancel_timeout`, `il_mac_hw_scan`, `il_fill_probe_req`, `il_setup_rx_scan_handlers`, and deferred scan work coordinate firmware power tables and hardware scanning with mac80211.
- Station APIs: `il_prep_station`, `il_add_station_common`, `il_send_add_sta`, `il_remove_station`, `il_clear_ucode_stations`, `il_restore_stations`, `il_get_free_ucode_key_idx`, `il_dealloc_bcast_stations`, `il_send_lq_cmd`, and `il_mac_sta_remove` maintain driver and firmware station-table state.
- Queue APIs: `il_rx_queue_space`, `il_rx_queue_update_write_ptr`, `il_rx_queue_alloc`, `il_txq_update_write_ptr`, `il_tx_queue_init`, `il_tx_queue_reset`, `il_tx_queue_free`, `il_cmd_queue_free`, and `il_queue_space` manage RX/TX circular DMA queues and write-pointer notification.
- mac80211-facing APIs include `il_init_geos`, `il_send_rxon_timing`, `il_set_rxon_hwcrypto`, `il_check_rxon_cmd`, `il_full_rxon_required`, `il_set_rxon_ht`, `il_set_rxon_channel`, `il_connection_init_rx_config`, `il_set_rate`, `il_mac_conf_tx`, `il_mac_add_interface`, `il_mac_remove_interface`, `il_mac_change_interface`, `il_mac_flush`, `il_mac_config`, `il_mac_reset_tsf`, `il_mac_bss_info_changed`, and `il_isr`.
- Core state lives in `struct il_priv`, including status bits, locks, queues, EEPROM data, channel info, station table, RXON state, scan state, power state, workqueue items, hardware parameters, configuration, and operation callbacks.

## Control Flow

Initialization-related paths read EEPROM through APM-enabled hardware access, validate the EEPROM signature, copy NVM contents, stop APM for power saving, then derive channel maps and supported bands. `il_init_geos` converts driver channel metadata into wiphy bands/rates/HT capability for mac80211.

Command flow starts with `il_send_cmd` choosing sync or async. `il_enqueue_hcmd` sizes the command through hardware-specific ops, validates command-buffer limits, rejects RF/CT kill states, copies payload into the command queue, DMA maps it, attaches it to a TFD, advances the queue write pointer, and rings hardware. `il_tx_cmd_complete` runs when a firmware response arrives, decodes the sequence into queue/index, unmaps DMA, stores reply pages or invokes callbacks, reclaims command queue entries, clears `S_HCMD_ACTIVE` for synchronous commands, and wakes waiters.

Scan flow begins at `il_mac_hw_scan`, stores the mac80211 scan request and band, and calls `il_scan_initiate`. Firmware scan notifications update scan start/result/completion state via registered RX handlers. Completion is deferred to workqueue context, where status bits are cleared, mac80211 is notified, deferred power/TX-power changes are applied, and the hardware-specific post-scan hook runs. Abort paths use either `C_SCAN_ABORT` or a forced completion if firmware does not respond.

Station flow allocates or finds a station slot under `sta_lock`, marks driver and firmware-in-progress bits, sends `C_ADD_STA`, processes the firmware response, and transitions to firmware-active state. Removal clears driver-active state, sends `C_REM_STA`, and deactivates the firmware slot on success. Restore paths replay driver-active stations after firmware state loss, optionally replaying link-quality tables.

RX/TX queue flow uses host DRAM circular buffers shared with firmware. RX write pointers are rounded to multiples of eight and may request NIC wakeup under power save. TX queues allocate command buffers, metadata, TFD DMA memory, optional SKB arrays, initialize watermarks, and delegate hardware queue setup to ops. Queue-full or skipped-command conditions schedule adapter restart work.

mac80211 configuration flow reacts to interface, BSS, channel, QoS, HT, association, beacon, and power changes by updating RXON state, sending timing/QoS/RXON/power commands, maintaining scan and association status bits, and delegating chip-specific operations where required.

## Dependencies

The file includes Linux kernel, PCI, DMA, SKB, LED, workqueue/timer, and mac80211 headers, then includes local `common.h`, which brings in the iwlegacy register, status, command, queue, station, and ops declarations. It depends on firmware ABI structures and constants from `commands.h`, hardware registers such as `CSR_GP_CNTRL`, `CSR_EEPROM_REG`, `HBUS_TARG_WRPTR`, and status bits such as `S_READY`, `S_SCANNING`, `S_HCMD_ACTIVE`, `S_POWER_PMI`, `S_FW_ERROR`, and kill states.

The implementation depends heavily on hardware-specific callbacks in `il->ops`: APM init/stop, EEPROM semaphore handling, command sizing, add-station command construction, queue setup and TFD handling, scan request/post-scan, LED commands, chain flag updates, TX power programming, and other device-specific behavior. It also depends on `il->cfg` for EEPROM size, regulatory band offsets, LED mode/compensation, TX power limits, and device capabilities.

## Integration Points

- mac80211 calls into this file for scanning, station removal, interface add/remove/change, TX queue config, flush, config changes, TSF reset, BSS info changes, and interrupt registration through exported symbols.
- Firmware integration uses command IDs and packed payloads from `commands.h`; every command send path and RX handler assumes those ABI layouts.
- PCI/DMA integration occurs through coherent RX/TX descriptor allocation, DMA map/unmap of host commands, hardware write pointer registers, suspend/resume callbacks, and APM reset/start/stop sequences.
- Workqueue and timer integration coordinates scan completion/abort, adapter restart, and watchdog checks for stuck queues.
- LED subsystem integration registers a `led_classdev` with either throughput or RF-state triggers and sends firmware LED commands.
- Regulatory and HT integration converts EEPROM channel flags into `ieee80211_supported_band`, channel flags, rates, and HT capabilities exposed to cfg80211/mac80211.

## Risks

- Locking is delicate. Register access uses `reg_lock`; station state uses `sta_lock`; host command queue uses `hcmd_lock`; many high-level paths assert or acquire `il->mutex`. Changing call order can introduce deadlocks, races, or sleeping in atomic context.
- Command lifecycle errors can corrupt DMA or hang synchronous callers. `CMD_WANT_SKB`, async callbacks, huge command buffers, command metadata flags, and reply page ownership must remain consistent across timeout and completion paths.
- Status bits are the control plane for readiness, scanning, power-save wakeups, RF/CT kill, firmware errors, and host-command activity. Missing a set/clear can leave mac80211 waiting, send commands to a dead device, or suppress required wakeups.
- EEPROM and channel-map parsing assumes valid cfg offsets and EEPROM size. Bad offsets, missing signatures, or invalid channel metadata affect regulatory behavior and supported-band exposure.
- RXON changes can invalidate firmware station and TX power state. The file contains helpers to detect full RXON requirements and restore stations, but callers must preserve ordering.
- Queue management assumes power-of-two sizes, reserved empty slots, and firmware-compatible pointer alignment. Off-by-one changes can make queues appear full/empty incorrectly or cause firmware DMA to stale entries.
- Hardware generation differences are abstracted through ops and shared wrappers. Using 4965-only link-quality paths or command sizes for 3945, or vice versa, can break firmware communication.

## Test and Build Signals

- A normal kernel/module build should validate exported symbols, command structure references, local callback prototypes, module parameters, and dependencies from `common.h`.
- Useful runtime signals include successful EEPROM read and channel map initialization, firmware command responses without `IL_CMD_FAILED_MSK`, completed hardware scans with mac80211 notification, station add/remove success statuses, valid TX command completions on the command queue, and watchdogs not scheduling adapter restarts.
- Error logs to watch include EEPROM signature/read timeouts, NIC access timeouts, command queue full, command timeout, RF/CT kill command rejection, scan abort failures, station table add/remove failures, invalid RXON command warnings, queue index range errors, and firmware error interrupts.
- Hardware or integration tests should exercise both 3945 and 4965 devices or mocks because shared code delegates critical size/layout/queue operations through generation-specific ops.
