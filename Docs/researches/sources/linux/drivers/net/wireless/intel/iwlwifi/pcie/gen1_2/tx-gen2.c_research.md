# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/pcie/gen1_2/tx-gen2.c

## Purpose

This file implements gen2 PCIe TX queue handling for Intel `iwlwifi`: TFD construction, DMA mapping/unmapping, A-MSDU/TSO support, TX queue space accounting, byte-count table updates, dynamic queue allocation/free through firmware commands, command queue initialization, data TX submission, and host command enqueueing.

## Important APIs/Data Structures

- `iwl_txq_gen2_tx()` queues a data `sk_buff` and device TX command to a gen2 TX queue.
- `iwl_txq_gen2_build_tfd()`, `iwl_txq_gen2_build_tx()`, and `iwl_txq_gen2_build_tx_amsdu()` build transmit frame descriptors and map command/header/payload buffers.
- `iwl_txq_gen2_build_amsdu()` uses Linux TSO helpers to construct GSO A-MSDU subframes on a TSO header page.
- `iwl_txq_gen2_set_tb()` appends transmit buffers to `struct iwl_tfh_tfd`; `iwl_txq_gen2_set_tb_with_wa()` adds a 4G-boundary hardware workaround.
- `iwl_txq_gen2_tfd_unmap()`, `iwl_txq_gen2_unmap()`, and `iwl_txq_gen2_free()` clean DMA mappings, TSO pages, SKBs, command buffers, timers, and queue memory.
- `iwl_txq_dyn_alloc()` and `iwl_txq_dyn_free()` allocate/free firmware-managed TVQM queues.
- `iwl_txq_gen2_init()` initializes command or fixed queues; `iwl_pcie_gen2_enqueue_hcmd()` enqueues host commands.
- Key structures are `struct iwl_txq`, `struct iwl_tfh_tfd`, `struct iwl_tfh_tb`, `struct iwl_cmd_meta`, `struct iwl_device_tx_cmd`, `struct iwl_tx_cmd_v9`, `struct iwl_tx_cmd`, byte-count tables, and TSO page metadata.

## Control Flow

For data TX, `iwl_txq_gen2_tx()` validates queue range and usage, linearizes oversized fragmented SKBs if needed, locks the queue, stops it near the high watermark, optionally places SKBs on `overflow_q`, assigns sequence numbers, clears command metadata, builds a TFD, updates byte-count table, starts the stuck timer if the queue was empty, advances the write pointer, writes the new pointer to hardware, and unlocks.

TFD building starts with `iwl_txq_gen2_build_tfd()`. It chooses TX command size by device family, detects QoS A-MSDU, computes 802.11 header length, and either builds GSO A-MSDU descriptors or normal descriptors. Normal TX maps first-TB bidirectional command data, the rest of the TX command plus 802.11 header, SKB head payload, page frags, and nested SKB fragments. A-MSDU TX pulls the WiFi header temporarily, uses `tso_start()`, `tso_build_hdr()`, and `tso_build_data()` to create subframes, maps payload chunks through the SG table, syncs generated headers, and restores the header.

Every TB append goes through `iwl_txq_gen2_set_tb()` or `iwl_txq_gen2_set_tb_with_wa()`. The workaround path detects TX buffers that cross a 4G boundary, allocates a workaround page, copies data, maps/syncs it, and uses that safer address instead. Metadata records which TBs require page unmap versus single unmap.

Dynamic queue allocation calls `iwl_txq_dyn_alloc()`, clamps/rounds queue size, allocates DMA-backed queue state and byte-count table, sends either legacy `SCD_QUEUE_CFG` or new `SCD_QUEUE_CONFIG_CMD`, then parses the firmware response in `iwl_pcie_txq_alloc_response()` to install the queue ID and write/read pointer. Freeing removes queue usage bits and calls the full queue cleanup path.

Host command enqueueing in `iwl_pcie_gen2_enqueue_hcmd()` validates command flags and data fragment layout, duplicates one `IWL_HCMD_DFL_DUP` fragment if needed, copies enough data into the static command buffer for the first TB/debug dump, maps remaining copied and nocopy/dup fragments, fills the wide command header, traces the host command, starts watchdog timing, advances the command queue write pointer under `reg_lock`, and returns the queue index.

## Dependencies

The file depends on Linux networking SKB/fragment APIs, TCP/TSO helpers, DMA mapping, timers, spinlocks, refcounts, and firmware command submission. It includes `internal.h`, CSR/IO helpers, TX firmware API headers, datapath commands, and scheduler definitions. It relies on shared PCIe TX helpers such as `iwl_pcie_txq_alloc()`, `iwl_txq_init()`, `iwl_pcie_prep_tso()`, `iwl_pcie_free_tso_pages()`, queue stop/wake helpers, wrap helpers, and op-mode SKB freeing.

## Integration Points

- `trans-gen2.c` initializes and frees the command queue through `iwl_txq_gen2_init()` and `iwl_txq_gen2_tx_free()`.
- RX command-response handling in `rx.c` reclaims command queue entries populated by `iwl_pcie_gen2_enqueue_hcmd()`.
- Firmware dynamic queue configuration is performed through `iwl_trans_send_cmd()` and response packets.
- Queue pressure integrates with op-mode/mac80211 flow control through `iwl_txq_stop()` and `iwl_trans_pcie_wake_queue()`.
- Error, stop, and remove flows call unmap/free functions to reclaim DMA mappings, SKBs, and command buffers.
- Hardware write pointers are updated via `HBUS_TARG_WRPTR`, matching wakeup repair handled elsewhere by `iwl_pcie_txq_check_wrptrs()`.

## Risks

- DMA mapping ownership is subtle: TB0 is persistent bidirectional DMA, TB1 and later may be single mappings, page mappings, TSO-page mappings, or duplicated host-command mappings.
- The 4G-boundary workaround must preserve cleanup expectations; wrong `meta->tbs` or `unmap` handling can leak or double-unmap.
- A-MSDU/TSO temporarily mutates SKB headers and TX command lengths; failure paths must restore/free correctly.
- Queue space accounting reserves entries to avoid ring full/empty ambiguity; incorrect high-water/overflow handling can stall TX.
- Dynamic queue allocation depends on firmware command version and response size; wrong version handling can allocate queues the firmware did not activate.
- Host command fragment rules forbid normal copied fragments after nocopy/dup fragments; violating this risks invalid TFD layout or debug dumps.
- Device-family command size differences before and after AX210 affect byte counts and first-TB layout.

## Test/Build Signals

- Build should cover `CONFIG_INET` enabled and disabled, because A-MSDU/TSO construction is conditional.
- Data-path runtime signals include successful TX status notifications, queue write/read pointer movement, no stuck timer expirations, no command queue full resets, and correct queue wake after cleanup.
- Stress cases should include high-fragment SKBs, GSO A-MSDU, nested SKB fragments, queue overflow, dynamic queue allocation/free, RF-kill stop during queued TX, and command queue pressure.
- Hardware/DMA-specific validation should watch for warnings about too many chunks, 4G-boundary DMA problems, mapping failures, byte-count table overflows, and queue index out-of-range warnings.
