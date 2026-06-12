# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/pcie/gen1_2/rx.c

## Purpose

This file implements the PCIe RX path for Intel `iwlwifi` gen1/gen2 transport, including receive-buffer descriptor allocation, RX queue initialization, NAPI polling, receive packet dispatch to op mode, interrupt handling, RF-kill/error interrupt handling, and ICT interrupt-table support. It supports both legacy single RX queue operation and multi-queue RFH-backed RX used by newer hardware families.

## Important APIs/Data Structures

- `iwl_pcie_rx_init()`, `iwl_pcie_gen2_rx_init()`, and `_iwl_pcie_rx_init()` allocate/reset RX queues, initialize NAPI, seed the RX buffer pool, and prepare RX buffer lists.
- `iwl_pcie_rx_stop()` stops RX DMA through different register paths for AX210+, multi-queue RFH, or legacy FH.
- `iwl_pcie_rxq_restock()` dispatches to `iwl_pcie_rxmq_restock()` or `iwl_pcie_rxsq_restock()` to move `struct iwl_rx_mem_buffer` objects from `rx_free` into hardware descriptor rings.
- `iwl_pcie_rx_handle()` is the main NAPI RX loop. It consumes closed RX descriptors, obtains the matching receive buffer, dispatches packets to `iwl_op_mode_rx()` or `iwl_op_mode_rx_rss()`, handles command-response reclaim, and restocks buffers.
- `iwl_pcie_irq_handler()`, `iwl_pcie_irq_msix_handler()`, and `iwl_pcie_irq_rx_msix_handler()` are threaded interrupt handlers for legacy/ICT and MSI-X operation.
- Core data structures are `struct iwl_rxq`, `struct iwl_rx_mem_buffer`, `struct iwl_rb_allocator`, `struct iwl_trans_pcie`, `struct iwl_rx_packet`, `struct iwl_rx_cmd_buffer`, RFH completion descriptors, and ICT table storage.

## Control Flow

Initialization starts with `_iwl_pcie_rx_init()`. If queues are absent it calls `iwl_pcie_rx_alloc()` to allocate `rxq`, `rx_pool`, `global_table`, queue descriptor DMA, used descriptor DMA for multi-queue devices, and shared status memory. It cancels allocator work, resets allocator counters/lists, frees old receive pages, initializes queue pointers/lists, registers and enables NAPI per RX queue, seeds allocator-owned empty RBDs plus default-queue used RBDs, and allocates pages through `iwl_pcie_rxq_alloc_rbs()`.

For non-gen2 startup, `iwl_pcie_rx_init()` configures hardware immediately using `iwl_pcie_rx_hw_init()` or `iwl_pcie_rx_mq_hw_init()`, restocks the default queue, and advances the write pointer. For gen2 startup, `iwl_pcie_gen2_rx_init()` only sets interrupt coalescing and prepares software queues; RFH configuration/restock is deferred until firmware alive because firmware configures RFH first.

On RX interrupt, legacy/ICT handling in `iwl_pcie_irq_handler()` acknowledges interrupt causes, schedules NAPI for queue 0, handles firmware load completion, RF-kill, wakeup, CT kill, SW/HW errors, reset-done, and ALIVE. MSI-X default handling in `iwl_pcie_irq_msix_handler()` reads MSI-X FH/HW cause registers, schedules shared RX queues when needed, and performs equivalent error/RF-kill/wakeup/alive handling. Pure RSS RX vectors use `iwl_pcie_irq_rx_msix_handler()` to schedule the queue-specific NAPI instance.

NAPI invokes `iwl_pcie_rx_handle()`. The function reads the firmware closed index, walks descriptors up to budget, obtains buffers with `iwl_pcie_get_rxb()`, rejects unsupported multi-RB fragmented frames, and calls `iwl_pcie_rx_handle_rb()` for normal buffers. That helper unmaps DMA, walks packets inside an RB, traces and dispatches packets to op mode, reclaims host command buffers when the sequence indicates a command response, then either remaps/reuses the page or moves the RBD to allocator ownership. Emergency mode allocates pages synchronously when allocator backlog grows too large.

## Dependencies

The file depends on Linux kernel DMA, page allocation, NAPI, interrupt, list, workqueue, waitqueue, and locking primitives. It uses transport helpers from `internal.h`, MMIO/prph access from `iwl-io.h` and `iwl-prph.h`, op mode callbacks from `iwl-op-mode.h`, context info definitions, and firmware debug/tracing helpers. Hardware behavior is selected from `trans->mac_cfg`, `trans->cfg`, `trans->conf`, and `trans->info`.

## Integration Points

- RX packets and notifications are delivered upward through `iwl_op_mode_rx()` and `iwl_op_mode_rx_rss()`.
- Command responses complete host commands through `iwl_pcie_hcmd_complete()` and wake wait queues when error/RF-kill paths clear `STATUS_SYNC_HCMD_ACTIVE`.
- TX integration appears in command reclaim, stuck timer deletion on firmware error, and wakeup handling via `iwl_pcie_txq_check_wrptrs()`.
- Transport lifecycle code in `trans.c` and `trans-gen2.c` calls RX init/free/stop/NAPI sync and ICT helpers.
- MSI-X setup in `trans.c` maps queues and vectors consumed by the handlers in this file.
- Debug/error paths call `iwl_trans_fw_error()`, `iwl_trans_schedule_reset()`, `iwl_force_nmi()`, and firmware dump hooks.

## Risks

- RX buffer lifecycle correctness is critical: a missed DMA unmap, stale `invalid` flag, or wrong `vid` mapping can corrupt memory or force NMI.
- Locking spans `rxq->lock`, allocator lock, `irq_lock`, and NAPI context; incorrect lock ordering or calling restock after APM stop can access unavailable hardware.
- Multi-queue descriptor formats vary by device family, especially AX210 and BZ completion descriptors.
- Emergency allocation logic intentionally bypasses normal allocator accounting; counter drift can starve queues or leak RBDs.
- Interrupt paths have hardware workarounds for ICT coalescing, masked causes, RF-kill storms, reset states, and shared MSI-X vectors, so simplification is risky.
- Fragmented multi-RB RX is currently discarded because upper layers are not prepared for it.

## Test/Build Signals

- Build coverage requires kernel compilation with this driver and device-family feature combinations that exercise legacy RX, multi-queue RFH, AX210+, BZ+, MSI, and MSI-X paths.
- Runtime signals include successful firmware alive, RX NAPI progress, command-response completion, no `Invalid rxb from HW` warnings, stable RF-kill toggling, and absence of RX allocator starvation logs.
- Debugfs `rx_queue` and `interrupt` entries expose RX indices, free counts, closed RB numbers, and interrupt counters.
- Error paths can be inspected through firmware dumps, CSR/FH dump output, NMI forcing, and reset scheduling behavior.
