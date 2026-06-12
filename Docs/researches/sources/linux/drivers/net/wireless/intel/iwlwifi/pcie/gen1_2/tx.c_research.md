# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/pcie/gen1_2/tx.c

## Purpose
This file implements legacy/gen1 iwlwifi PCIe transmit support: DMA allocation, transmit frame descriptor construction, scheduler queue programming, host command submission, data TX, reclamation, queue freeze handling, and synchronous/asynchronous host command completion. It is the transport-side bridge between mac80211/op-mode TX requests and device-visible PCIe/FH/SCD rings.

## Important APIs/data structures
Key exported entry points include `iwl_pcie_alloc_dma_ptr()`, `iwl_pcie_free_dma_ptr()`, `iwl_pcie_tx_start()`, `iwl_trans_pcie_tx_reset()`, `iwl_pcie_tx_stop()`, `iwl_pcie_tx_free()`, `iwl_pcie_txq_alloc()`, `iwl_txq_init()`, `iwl_pcie_tx_init()`, `iwl_trans_pcie_txq_enable()`, `iwl_trans_pcie_txq_disable()`, `iwl_pcie_enqueue_hcmd()`, `iwl_pcie_hcmd_complete()`, `iwl_trans_pcie_tx()`, `iwl_pcie_reclaim()`, `iwl_pcie_set_q_ptrs()`, `iwl_pcie_freeze_txq_timer()`, and `iwl_trans_pcie_send_hcmd()`.

Core data structures are `struct iwl_trans`, `struct iwl_trans_pcie`, `struct iwl_txq`, `struct iwl_pcie_txq_entry`, `struct iwl_tfd`, `struct iwl_cmd_meta`, `struct iwl_host_cmd`, `struct iwl_device_cmd`, and `struct sk_buff`. The file also manages DMA helper structures such as `struct iwl_dma_ptr`, TSO header pages, scatter-gather tables, and SCD byte-count tables.

## Control flow
Initialization allocates queue memory, command buffers, TFD rings, first-TB DMA buffers, scheduler byte-count tables, and a keep-warm buffer. `iwl_pcie_tx_init()` then resets FH/SCD state, initializes queue software state, writes hardware queue base addresses, and activates the command queue through `iwl_pcie_tx_start()`.

Host commands enter through `iwl_trans_pcie_send_hcmd()`. Async commands enqueue and return; sync commands set `STATUS_SYNC_HCMD_ACTIVE`, enqueue, wait on `wait_command_queue`, and handle timeout, RF-kill, firmware-error, and response-packet cases. `iwl_pcie_enqueue_hcmd()` builds headers, copies or maps payload chunks, updates the command queue write pointer, optionally blocks data TX queues, and keeps the NIC awake for affected hardware. `iwl_pcie_hcmd_complete()` unmaps TFD buffers, steals response pages when requested, unblocks TX queues, reclaims command entries, clears sync state, and wakes waiters.

Data TX enters through `iwl_trans_pcie_tx()`. It validates queue usage, linearizes excessive fragments, programs the TX command sequence and scratch pointer, maps TB0/TB1 and payload fragments, handles A-MSDU/TSO via `iwl_fill_data_tbs_amsdu()` when available, updates the SCD byte-count table, advances the software write pointer, and rings the hardware write pointer unless a fragment sequence must delay it. Completion uses `iwl_pcie_reclaim()` to collect SKBs up to a sequence number, unmap/free DMA, invalidate byte-count table entries, drain overflow queues, and wake stopped mac80211 queues.

## Dependencies
The file depends on Linux networking and DMA primitives (`sk_buff`, scatter-gather, TSO helpers, DMA mapping, timers, spinlocks), PCIe iwlwifi register access (`iwl_read32()`, `iwl_write32()`, direct/prph accessors), firmware API headers, SCD/FH register definitions, iwlwifi tracing/debug helpers, and gen2 fallbacks for mixed transport paths.

## Integration points
The op-mode calls into this file through transport TX and host-command operations. Firmware completion and TX status paths call `iwl_pcie_hcmd_complete()` and `iwl_pcie_reclaim()`. Queue enable/disable functions are used by aggregation setup, station/TID scheduling, command queue activation, and reset/stop flows. `pcie/utils.h` helpers are used for masked register bit manipulation during NIC wake handling.

## Risks
The highest-risk areas are DMA lifetime and pointer arithmetic: TFD unmap paths must mirror mapping paths for command, data, TSO, A-MSDU, and overflow cases. Queue wrap logic assumes power-of-two queue sizes and must preserve the distinction between command indexes and TFD indexes. Locking spans IRQ, bottom-half, reclaim, and transmit contexts, so changes can deadlock or race if queue locks, reclaim locks, or `reg_lock` ordering changes. Hardware quirks such as SCD write-pointer steps, wake-up workarounds, byte-count duplication, and gen1/gen2 branching are fragile.

## Test/build signals
Build coverage comes from iwlwifi PCIe transport compilation with legacy/gen1 support and `CONFIG_INET` variants for A-MSDU TSO code. Runtime signals include host-command timeout logs, command queue full resets, stuck queue timer NMIs, SCD queue dumps, DMA mapping failures, TX reclaim warnings, and mac80211 queue wake/stop behavior under traffic and RF-kill/reset tests.
