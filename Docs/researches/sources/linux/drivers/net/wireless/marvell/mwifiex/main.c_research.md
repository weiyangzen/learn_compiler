# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/main.c

## Purpose

`main.c` is the central mwifiex driver lifecycle and work dispatcher. It registers adapter/private structures, requests firmware, completes firmware initialization, creates default virtual interfaces, runs the main command/event/TX/RX processing loop, implements netdev operations, handles device dump collection, and exposes add/remove/reinit/shutdown APIs for bus-specific frontends.

## Important APIs/Data Structures

- Module parameters and globals:
  - `debug_mask`, `cal_data_cfg`, `driver_mode`, `mfg_mode`, `aggr_ctrl`
  - `driver_version`
  - `mwifiex_1d_to_wmm_queue`
- Adapter lifecycle:
  - `mwifiex_add_card()`
  - `mwifiex_remove_card()`
  - `mwifiex_shutdown_sw()`
  - `mwifiex_reinit_sw()`
  - Internal `mwifiex_register()`, `mwifiex_unregister()`, `_mwifiex_fw_dpc()`, `mwifiex_init_hw_fw()`, `mwifiex_uninit_sw()`, and `mwifiex_free_adapter()`
- Work scheduling:
  - `mwifiex_queue_main_work()`
  - `mwifiex_main_process()`
  - Internal RX and host-MLME work handlers
- TX/RX/netdev operations:
  - `mwifiex_queue_tx_pkt()`
  - `mwifiex_clone_skb_for_tx_status()`
  - `mwifiex_set_mac_address()`
  - Static netdev ops for open, stop, xmit, set MAC, multicast, timeout, stats, and queue selection
- Diagnostics:
  - `mwifiex_upload_device_dump()`
  - `mwifiex_drv_info_dump()`
  - `mwifiex_prepare_fw_dump_info()`
  - `_mwifiex_dbg()`
- Wakeup and platform integration:
  - `mwifiex_probe_of()`
  - `mwifiex_irq_wakeup_handler()`

## Control Flow

Card addition:

1. `mwifiex_add_card()` calls `mwifiex_register()` to allocate adapter and private slots, copy `if_ops`, initialize the bus interface, locks, lists, and command timer.
2. It probes optional device-tree wake IRQ, initializes adapter flags/wait queues, creates workqueues, registers the bus device, creates host MLME workqueue if enabled, and calls `mwifiex_init_hw_fw()` asynchronously.
3. Firmware callback `mwifiex_fw_dpc()` calls `_mwifiex_fw_dpc()`.
4. `_mwifiex_fw_dpc()` downloads firmware, requests optional calibration data, enables interrupts, calls `mwifiex_init_fw()`, registers cfg80211, initializes channel scan gap data, creates default STA plus optional AP/P2P interfaces, logs driver version, marks adapter up, releases firmware, and completes `fw_done`.

Main processing:

1. `mwifiex_queue_main_work()` schedules `main_work` unless main processing is already active, in which case it sets `more_task_flag`.
2. `mwifiex_main_process()` serializes with `main_proc_lock`.
3. It handles RX pressure, pending interrupts, RX work scheduling, power-save wakeup, card awake/sleep state, events, command responses, sleep confirmation, pending command execution, normal TX queue, bypass TX queue, WMM TX queue, and delayed null packet sleep entry.
4. If more work arrived while processing, it loops again before releasing `mwifiex_processing`.

Netdev TX:

1. `mwifiex_hard_start_xmit()` validates removal state and skb length/headroom.
2. It fills mwifiex TX control block metadata, optionally clones skb for firmware TX status, timestamps the skb, performs TDLS checks, and queues through `mwifiex_queue_tx_pkt()`.
3. `mwifiex_queue_tx_pkt()` maps 802.1d priority to WMM queue, throttles netdev queues on `MAX_TX_PENDING`, chooses bypass queue for EAPOL/mgmt/TDLS, and schedules main work.

Removal/shutdown:

1. `mwifiex_remove_card()` calls `mwifiex_uninit_sw()` if up, disables wake, unregisters bus device, and frees the adapter.
2. `mwifiex_uninit_sw()` disables interrupts, marks surprise removed, destroys workqueues, stops/detaches netdevs, shuts down driver state, removes virtual interfaces, unregisters/free wiphy, frees channel stats and command buffers.

## Dependencies

- Includes Linux suspend/socket headers and `main.h`, `wmm.h`, `cfg80211.h`, and `11n.h`.
- Uses bus callback table `struct mwifiex_if_ops` extensively: init/cleanup/register/unregister, firmware download, interrupt control, wakeup, card reset, register dump, RX deaggregation, device up/down.
- Uses firmware APIs from `init.c`: `mwifiex_init_fw()`, `mwifiex_shutdown_drv()`, `mwifiex_free_cmd_buffers()`, and `mwifiex_dnld_fw()`.
- Uses cfg80211 and netdev APIs for interface creation/deletion, scans, scheduled scans, carrier, queues, classification, and disconnection.
- Uses WMM, TDLS, command, event, debug, power-save, and device dump helpers declared in `main.h`.

## Integration Points

- Bus modules call `mwifiex_add_card()` and `mwifiex_remove_card()` with their `if_ops` table and card context.
- Firmware and cfg80211 initialization joins `init.c` adapter setup with virtual interface creation.
- `mwifiex_main_process()` is the integration point for interrupt handlers, command response processing, event processing, TX scheduling, RX work, and power-save state.
- Netdev operations connect Linux networking stack TX/multicast/MAC/timeout calls to mwifiex command and queue paths.
- Device dump functions combine driver info and firmware memory regions into `dev_coredumpv()`.
- Reinit/shutdown APIs are used by reset and power-management flows.

## Risks

- The main loop is highly stateful. Incorrect ordering among interrupt processing, sleep state, command execution, and TX queues can deadlock commands or send data while firmware sleeps.
- Workqueue teardown must occur after interrupts are disabled and before freeing state, or stale work can access freed adapter/private objects.
- Firmware async completion uses `fw_done`; shutdown/reinit paths must wait and reinitialize completion correctly.
- Netdev TX returns success after dropping invalid packets/removal-state packets, so stats and debug counters are important for diagnosing silent drops.
- Device dump string construction uses repeated `sprintf()` into allocated dump buffers; sizing logic must remain conservative.
- `mwifiex_set_mac_address()` mutates `priv->curr_addr` before sending firmware command and must restore it on failure.
- `mwifiex_clone_skb_for_tx_status()` uses an IDR and cloned/original skb ownership; error branches must avoid leaks and double frees.

## Test/Build Signals

- Build signals: all exported symbols resolve for bus modules; no missing cfg80211/netdev API fields for the target kernel.
- Bring-up test: `mwifiex_add_card()` reaches firmware active, cfg80211 registration, default interface creation, and `adapter->is_up = true`.
- TX/RX test: packets enter WMM and bypass queues, main work drains them, RX work handles normal and aggregated data.
- Power-save test: sleep/wakeup transitions do not trip the wakeup timer and delayed null packet path enters sleep only when queues and commands are idle.
- Reset/remove test: no pending RX/TX/CMD counters, no workqueue use-after-free, and virtual interfaces/wiphy are removed cleanly.
- Dump test: driver and firmware dump paths produce bounded devcoredump data and clear `adapter->devdump_data`.
