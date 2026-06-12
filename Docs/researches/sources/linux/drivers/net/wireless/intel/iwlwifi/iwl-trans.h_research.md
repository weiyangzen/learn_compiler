# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-trans.h

## Purpose
`iwl-trans.h` defines the common iwlwifi transport-layer contract. It describes host command buffers, RX packet buffers, transport state/status, configuration supplied by op-mode, TX queue metadata, debug/DRAM/PNVM data, reset modes, and the exported transport API used above PCIe internals.

## Important APIs/Data Structures
- RX/command types: `struct iwl_rx_packet`, `struct iwl_device_cmd`, `struct iwl_device_tx_cmd`, `struct iwl_host_cmd`, and `struct iwl_rx_cmd_buffer`.
- State/config: `enum iwl_trans_status`, `enum iwl_trans_state`, `struct iwl_trans_config`, `struct iwl_trans_info`, and `struct iwl_trans`.
- Debug/memory types: `struct iwl_dump_sanitize_ops`, `struct iwl_trans_debug`, `struct iwl_dram_data`, `struct iwl_dram_regions`, `struct iwl_fw_mon`, `struct iwl_self_init_dram`, `struct iwl_imr_data`, and `struct iwl_pnvm_image`.
- TX queue types: `struct iwl_cmd_meta`, `struct iwl_pcie_txq_entry`, `struct iwl_txq`, and SCD config structures.
- Inline helpers handle response freeing, RX buffer pages, RX buffer sizing, TXQ enable defaults, memory read/write32 convenience, firmware error scheduling, state queries, device id extraction, and TOP-reset support checks.

## Control Flow
The header declares lifecycle flow from allocation to hardware start, firmware start, alive, operation, stop, op-mode leave, and free. Inline firmware-error helpers transition state to `NO_FW`, set status bits, notify op-mode, and queue reset work. TXQ inline wrappers build SCD config before calling `iwl_trans_txq_enable_cfg()`.

## Dependencies
It depends on Linux IEEE80211, MM/page helpers, lockdep, firmware declarations, iwl debug/config/fw image headers, command header APIs, TXQ firmware APIs, and debug TLV definitions.

## Integration Points
This is the main API boundary between op-mode, NVM/PHY utilities, IO helpers, and PCIe transport implementations. PCIe-specific code fills `trans_specific[]`, implements declared lower-level functions, and uses the shared state/queue/debug structures.

## Risks
Many structures mirror firmware or hardware DMA expectations and are packed or alignment-sensitive. The `struct iwl_trans` common prefix and flexible private area must be allocated consistently. Status bits drive concurrency and recovery; incorrect transitions can allow I/O to a dead device or suppress needed reset. Host command flags control DMA mapping/copy behavior and response lifetime, so misuse can leak pages or access freed buffers.

## Test/Build Signals
Build validates all users of the transport ABI and packed structures. Runtime signals include correct RX packet length parsing, command response freeing, queue allocation, firmware-error recovery, debug dump collection, PNVM/reduce-power loading, and stable operation across gen1/gen2 PCIe hardware.
