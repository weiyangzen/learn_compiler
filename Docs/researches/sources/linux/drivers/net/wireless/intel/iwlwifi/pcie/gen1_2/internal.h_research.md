# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/pcie/gen1_2/internal.h

## Purpose
This header defines the private PCIe transport interface shared by Intel iwlwifi gen1/gen2 PCIe implementation files. It centralizes RX/TX queue data structures, interrupt state, transport-private state, DMA/TSO helpers, context-info cleanup helpers, inline interrupt controls, rfkill/debug predicates, and prototypes for transport operations implemented across the PCIe source directory.

## Important APIs/data structures
- RX structures include `struct iwl_rx_mem_buffer`, `struct iwl_rx_transfer_desc`, `struct iwl_rx_completion_desc`, `struct iwl_rx_completion_desc_bz`, `struct iwl_rxq`, and `struct iwl_rb_allocator`.
- Interrupt and state structures include `struct isr_statistics`, `enum iwl_shared_irq_flags`, `enum iwl_pcie_fw_reset_state`, and `enum iwl_pcie_imr_status`.
- TX structures include `struct iwl_pcie_txqs`, `struct iwl_tso_hdr_page`, and `struct iwl_tso_page_info`.
- `struct iwl_trans_pcie` is the main transport-private object containing RX queues, TX queues, context-info pointers, DMA allocations, PCI BAR data, interrupt masks, debug state, wait queues, firmware-reset state, PNVM/reduced-power DRAM regions, command pool, and power-management flags.
- Inline helpers include `IWL_TRANS_GET_PCIE_TRANS()`, `iwl_get_closed_rb_stts()`, `iwl_pcie_clear_irq()`, `iwl_txq_get_tfd()`, `iwl_txq_crosses_4g_boundary()`, `iwl_txq_stop()`, `iwl_trans_pcie_wake_queue()`, `iwl_disable_interrupts()`, `iwl_enable_interrupts()`, `iwl_enable_fw_load_int_ctx_info()`, `iwl_enable_rfkill_int()`, and `iwl_is_rfkill_set()`.
- The bottom half of the header declares RX, TX, interrupt, context, firmware, debugfs, register access, D3, IMR, and gen1/gen2 transport functions.

## Control flow
The header does not own a standalone runtime flow, but it encodes the shared mechanics used by implementation files. RX queue helpers abstract status descriptor differences before and after AX210. TX helpers calculate circular queue indexes, map TFD addresses, protect queue stop/wake state, and provide TSO page DMA address lookup. Context helpers count firmware sections until separator markers and free firmware-image DMA allocations.

Interrupt helpers set `STATUS_INT_ENABLED` and program either legacy INT-A masks or MSI-X FH/HW masks. Firmware-load interrupt setup narrows interrupts to FH TX for older load flow or ALIVE/reset-done plus RX/FH causes for context-info self-load. Rfkill interrupt setup enables only rfkill causes and configures wake-from-L1A behavior on newer devices.

## Dependencies
This header depends on Linux PCI, NAPI, IRQ, spinlock, SKB, waitqueue, timer, CPU, and DMA types, plus iwlwifi transport, firmware, CSR, FH, debug, IO, op-mode, driver, and context-info headers. It is private to the PCIe transport layer and assumes implementation files maintain the lock discipline documented by fields such as `irq_lock`, `reg_lock`, allocator locks, and `mutex`.

## Integration points
Nearly every PCIe transport implementation includes this header to access `struct iwl_trans_pcie` and shared inline helpers. MVM/MLD/DVM op modes interact indirectly through transport callbacks declared here, such as TX submission, command enqueue, firmware start/stop, RX queue DMA data, register access, debug dump, and D3 suspend/resume. Context-info files use the firmware-section and cleanup helpers; `drv.c` uses probe/remove and resume support declarations.

## Risks
Because this header defines transport-private layout, field changes can affect many implementation files at once. Interrupt mask helpers differ between MSI-X and legacy INTx/MSI paths, so incorrect mask polarity can disable required causes or leave interrupts storming. TFD and queue-index helpers depend on gen1/gen2 queue-size assumptions. DMA helpers around TSO pages and 4 GiB boundaries protect hardware errata; weakening them risks hard-to-debug DMA failures. Many prototypes rely on external lock and lifetime rules that are not enforceable by the compiler.

## Test/build signals
Build signals include successful compilation of all PCIe transport objects under debugfs, MSI-X, gen1, gen2, and multiple op-mode configurations. Runtime signals include RX buffer recycling, TX queue stop/wake callbacks, firmware-load interrupts, rfkill interrupts, TSO traffic, context-info firmware boot, D3 transitions, and debug dump paths behaving without lockdep or DMA warnings. Focused tests should cover MSI-X and non-MSI-X interrupt programming, AX210 versus older RX status formats, queue wrap behavior, TSO page reuse/freeing, rfkill state reads under mutex, and firmware-section cleanup.
