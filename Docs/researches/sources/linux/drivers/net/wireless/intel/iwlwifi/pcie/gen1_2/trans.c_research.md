# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/pcie/gen1_2/trans.c

## Purpose

This file is the main PCIe transport implementation for gen1/gen2 Intel `iwlwifi` devices. It handles transport allocation/probe/remove, hardware bring-up and shutdown, firmware loading for legacy paths, MSI/MSI-X setup, register access, RF-kill and reset handling, D3 suspend/resume, debugfs, firmware/error dump collection, DMA monitor buffers, product reset, and shared utility operations used by RX/TX code.

## Important APIs/Data Structures

- `iwl_pci_gen1_2_probe()` allocates the transport, reads hardware/RF IDs, selects config, sets RX queue counts, registers with the driver core, and exposes debugfs.
- `iwl_trans_pcie_alloc()` builds `struct iwl_trans` plus `struct iwl_trans_pcie`, configures DMA masks, TX command pool, TFD metadata, byte-count pool, NAPI dummy netdev, workqueues, interrupts, ICT/MSI-X, waitqueues, locks, and debug state.
- `_iwl_trans_pcie_start_hw()` and `iwl_trans_pcie_start_hw()` prepare the card, clear persistence, reset, run APM init, initialize interrupt mapping, enable RF-kill interrupts, and update `is_down`/`opmode_down`.
- `iwl_trans_pcie_start_fw()` is the legacy firmware load path, using `iwl_pcie_nic_init()`, FH firmware DMA chunks, and CPU reset release.
- `iwl_trans_pcie_stop_device()` and `_iwl_trans_pcie_stop_device()` shut down interrupts, ICT, NAPI, TX/RX DMA, APM, MAC access, and RF-kill state.
- Register APIs include `iwl_trans_pcie_read32()`, `write8()`, `write32()`, `read_prph()`, `write_prph()`, `grab_nic_access()`, `release_nic_access()`, and `read_mem()`.
- Reset/product reset APIs include `iwl_trans_pcie_reset()`, `iwl_trans_pcie_removal_wk()`, ACPI DSM helpers, and `_PRR`/`_RST` fallback to `pci_reset_function()`.
- Dump/debug APIs include `iwl_trans_pcie_dump_data()`, CSR/FH/FW monitor dump helpers, and debugfs file operations.

## Control Flow

Probe enters `iwl_pci_gen1_2_probe()`. It calls `iwl_trans_pcie_alloc()` to allocate transport-private state, configure DMA/TX/NAPI/workqueue/interrupt resources, and initialize debug TLVs. Probe then prepares and activates the card to read CRF/RF information, maps RF ID from CRF if OTP RF ID is blank, chooses an `iwl_cfg`, sets `num_rx_bufs`, stores PCI link speed for discrete devices, records transport info, checks ME status, prepares card ownership again, starts the higher-level driver with `iwl_drv_start()`, and registers transport debugfs.

Hardware start runs through `_iwl_trans_pcie_start_hw()` under the transport mutex. It prepares card ownership, clears persistence bits, software-resets and retakes ownership, applies a 22000 integrated power-gating workaround when needed, runs APM init, configures MSI-X/ICT interrupt mapping, enables RF-kill interrupts, marks opmode up and transport not down, and samples RF-kill.

Legacy firmware start in `iwl_trans_pcie_start_fw()` prepares card hardware, synchronizes RF-kill interrupts, checks RF-kill and `is_down`, initializes NIC/RX/TX via `iwl_pcie_nic_init()`, enables firmware-load interrupts, loads firmware sections by DMA through `iwl_pcie_load_section()` and `iwl_pcie_load_firmware_chunk()`, applies debug monitor destinations, releases CPU reset, and rechecks RF-kill.

Shutdown in `_iwl_trans_pcie_stop_device()` disables interrupts and ICT, synchronizes IRQs unless called from IRQ, syncs NAPI, stops TX/RX DMA, disables DMA clocks on older APMG devices, clears MAC access, stops APM, retakes ownership, restores MSI-X mapping for RF-kill interrupt delivery, clears active status bits, and enables RF-kill-only interrupt handling.

D3 suspend/resume performs optional persistence, AX210+ suspend/resume handshakes via waitqueues, interrupt teardown/reinit, power-source changes, optional TX/RX reset, and device-reset detection through CSR reset bits.

## Dependencies

The file depends heavily on Linux PCI, ACPI, IRQ, debugfs, DMA, netdev/NAPI, workqueue, module, waitqueue, seq_file, vmalloc, and locking APIs. It includes shared Intel transport headers, firmware debug/error dump APIs, TX API definitions, ACPI helpers, MEI integration, context-info v2, and PCIe utilities. It calls RX functions from `rx.c`, legacy TX functions, gen2 TX functions, context-info helpers, op-mode callbacks, and firmware/debug TLV logic.

## Integration Points

- Probe/remove connect PCI devices to the `iwl_drv` core through `iwl_drv_start()` and `iwl_drv_stop()`.
- Interrupt setup links `rx.c` handlers to either MSI-X vectors or a threaded MSI/INTx path with ICT.
- Firmware loading integrates with interrupt handlers via `ucode_write_waitq` and `ucode_write_complete` set on FH_TX interrupts.
- RX/TX lifecycle is delegated to `iwl_pcie_rx_init/free/stop`, `iwl_pcie_tx_init/stop/free`, and gen2 `iwl_txq_gen2_*`.
- RF-kill integration reports state through `iwl_op_mode_hw_rf_kill()` and can trigger stop-device for non-gen2 transports.
- Debugfs exposes transport internals for queues, interrupts, CSR/FH registers, RF-kill override, RF name, firmware monitor data, and reset requests.
- Error dump integration packages TX commands, CSR, FH registers, RX buffers, paging memory, and firmware monitor data for higher-level dump consumers.

## Risks

- Transport allocation has many resources with ordered cleanup; missing one branch can leak DMA memory, IRQs, workqueues, netdevs, or caches.
- Hardware access requires correct `grab_nic_access()`/`release_nic_access()` pairing with bottom halves and `reg_lock`; mistakes can deadlock or access sleeping hardware.
- MSI-X vector sharing logic affects RX queue count and interrupt cause mapping; off-by-one errors can route causes to wrong handlers.
- Firmware loading depends on waitqueue completion from interrupts; interrupt masking or FH cause handling errors manifest as chunk-load timeouts.
- Product reset/remove work runs asynchronously and manipulates PCI devices and module references; incorrect mode handling can remove the wrong function or race module unload.
- Debugfs monitor reads rely on wrap counters and write pointers from firmware; out-of-sync state can produce partial or misleading data.
- Device-family branches for BZ, AX210, 22000, 9000, integrated/discrete, and gen2 versus non-gen2 are dense and not interchangeable.

## Test/Build Signals

- Build signals include successful compilation with `CONFIG_IWLWIFI_DEBUGFS`, `CONFIG_ACPI`, `CONFIG_SMP`, `CONFIG_IWLMVM`, and `CONFIG_IWLMLD` combinations.
- Probe logs should show PCI IDs, hardware revision, RF ID/CRF/CNV information, config detection, and optional link speed.
- Runtime bring-up should show hardware ready, APM init, interrupt capability selection, firmware load completion, firmware alive, and stable RF-kill state.
- Failure signals include card ownership failures, firmware chunk timeout, command queue full reset scheduling, hardware access timeout with CSR dumps, D3 handshake timeouts, and reset/remove scheduling logs.
- Debugfs files `rx_queue`, `tx_queue`, `interrupt`, `csr`, `fh_reg`, `rfkill`, `monitor_data`, `rf`, and `reset` provide manual validation paths.
