# Research: sources/linux/drivers/net/wireless/marvell/mwl8k.c

## Purpose

This file is the complete Marvell TOPDOG mwl8k PCI mac80211 driver. It handles PCI probing, firmware loading and switching, DMA descriptor rings, interrupt/tasklet RX and TX, firmware command submission, AP/STA interface operations, encryption programming, AMPDU setup, channel/power/radio control, multicast filtering, survey collection, and mac80211 registration.

## Important APIs and Data Structures

- `struct mwl8k_priv` is the central device state: PCI resources, firmware images, AP/STA capabilities, DMA queues, firmware command locking, VIF list, TX/RX tasklets, AMPDU streams, survey data, and restart state.
- `struct mwl8k_rx_queue` and `struct mwl8k_tx_queue` track descriptor rings, SKBs, DMA addresses, head/tail indices, and queue lengths.
- `struct rxd_ops` abstracts AP versus STA RX descriptor layout through `rxd_init`, `rxd_refill`, and `rxd_process`.
- `struct mwl8k_vif` and `struct mwl8k_sta` store mac80211 private data for firmware MAC IDs, WEP key cache, BSSID, peer ID, and AMPDU eligibility.
- `struct mwl8k_cmd_pkt` and many command-specific structs define the firmware command ABI.
- `mwl8k_ops` is the mac80211 operations table exposed to the stack.
- `mwl8k_pci_id_table` and `mwl8k_info_tbl` map PCI IDs to firmware files, AP firmware API versions, and RX descriptor handlers.

## Control Flow

Probe starts in `mwl8k_probe()`: enable PCI, map SRAM/register BARs, allocate `ieee80211_hw`, choose preferred/alternate firmware based on `ap_mode_default`, and request firmware asynchronously. Firmware callbacks run through `mwl8k_fw_state_machine()`, which loads helper and preferred or alternate firmware, then calls `mwl8k_firmware_load_success()`.

Firmware initialization resets hardware, transfers firmware blocks, waits for AP or STA ready codes, allocates DMA cookies, initializes locks/tasklets/work items, probes hardware capabilities, configures bands, and registers mac80211. AP firmware learns queue offsets from `GET_HW_SPEC`; STA firmware initializes TX queues before `GET_HW_SPEC`.

Runtime start/stop is driven by mac80211. `mwl8k_start()` installs the IRQ handler, enables tasklets and interrupts, turns the radio on, configures scan/rate/WMM defaults, and wakes queues. `mwl8k_stop()` disables radio, interrupts, tasklets, workers, and reclaims queued TX SKBs.

TX enters `mwl8k_tx()` then `mwl8k_txq_xmit()`. Frames are wrapped with the firmware DMA header, optional crypto padding is added, sequence numbers are assigned when requested, queue/priority and BA stream handling are selected, data is DMA-mapped, a descriptor is filled, and firmware is kicked. TX completion is interrupt-driven through `mwl8k_tx_poll()` and `mwl8k_txq_reclaim()`, which unmaps DMA, restores the 802.11 header, updates status, and reports completion to mac80211.

RX starts with `mwl8k_rxq_init()` and `rxq_refill()`. `mwl8k_rx_poll()` calls `rxq_process()`, which checks descriptor ownership through AP/STA `rxd_ops`, unmaps DMA, handles beacon capture for finalize-join, annotates crypto status, removes the DMA header, and passes frames to `ieee80211_rx_irqsafe()`.

Firmware commands are serialized by `mwl8k_fw_lock()` and `mwl8k_post_cmd()`. The lock stops mac80211 TX queues and waits for firmware TX rings to drain before submitting DMA-backed commands. Some AP commands temporarily stop running BSSes and restart them after command completion.

## Dependencies

The file depends on Linux PCI, firmware loading, DMA mapping, workqueue/tasklet/IRQ, completions, spinlocks, mutexes, and mac80211/cfg80211 APIs. It uses firmware files under `mwl8k/`, hardware register constants, and command ABIs understood by Marvell firmware.

Internal dependencies are mostly self-contained in this file, but it relies heavily on mac80211 helpers for VIF/station callbacks, TX/RX status reporting, BA session management, channel definitions, multicast filtering, and hardware registration.

## Integration Points

- PCI subsystem calls `mwl8k_probe()` and `mwl8k_remove()`.
- Firmware loader invokes `mwl8k_fw_state_machine()` for asynchronous firmware availability.
- mac80211 calls the operations in `mwl8k_ops` for TX, start/stop, interface add/remove, configuration, BSS changes, keys, station add/remove, EDCA, stats, survey, AMPDU, and scan notifications.
- Interrupts feed TX reclaim, RX processing, firmware command completion, queue-empty kicks, and BA watchdog work.
- AP/STA firmware differences affect RX descriptor parsing, supported interface modes, queue setup, rate commands, key handling, and interface switching.

## Risks

- Firmware command locking is recursive and also stops TX queues; mistakes can deadlock or leave queues stopped.
- The driver supports firmware reload and hardware restart while mac80211 may re-add interfaces, so VIF/macid state must be cleaned carefully.
- DMA ring ownership, barriers, and descriptor status bits are hardware-sensitive.
- AMPDU stream state crosses TX fast path, mac80211 BA callbacks, and firmware BA commands under `stream_lock`.
- AP and STA firmware ABIs differ in descriptors, commands, queue counts, and supported interface behavior.
- Several paths allocate with atomic context constraints, especially RX beacon capture and TX fast path handling.

## Test/Build Signals

Build signals include successful compilation with PCI and mac80211 support and correct `MODULE_FIRMWARE()` references. Runtime signals include firmware load success logs, AP/STA ready detection, `GET_HW_SPEC` capability reporting, IRQ delivery, TX ring drain logs, RX/TX tasklet progress, interface add/remove, AP firmware API version checks, WMM/EDCA programming, key install/remove, scan survey updates, and AMPDU BA setup/teardown.

High-value tests cover both AP and STA firmware modes, firmware fallback, interface switching that triggers firmware reload, TX/RX traffic, multicast/promiscuous filtering, hardware crypto, station add/remove, AMPDU start/stop, firmware restart after TX ring timeout, and PCI remove cleanup after asynchronous firmware loading.
