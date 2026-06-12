# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/pcie/pcie.c

## Purpose
This file is the generic PCIe bus driver for qtnfmac. It probes Quantenna PCIe devices, maps BARs, selects the chip-specific Pearl or Topaz implementation, initializes common PCIe state, manages shared-memory IPC for control traffic, starts firmware bringup, and handles remove/suspend/resume delegation.

## Important APIs/Data Structures
Important exported APIs are `qtnf_pcie_control_tx`, `qtnf_pcie_alloc_skb_array`, `qtnf_pcie_fw_boot_done`, and `qtnf_pcie_init_shm_ipc`. The main data structure is `qtnf_pcie_bus_priv`, defined in `pcie_priv.h`, embedded after `qtnf_bus` by chip-specific allocators. Module parameters configure MSI use, TX/RX descriptor counts, flash boot, and firmware block size.

## Control Flow
Probe verifies PCIe, tunes MPS, enables the device, sets bus mastering, maps SYSCTL, DMA, and shared-memory BARs, reads chip ID, allocates the appropriate bus, initializes locks/workqueue/statistics, sets DMA mask, allocates a dummy mux netdev, initializes IRQ mode, saves PCI state, calls the chip-specific `probe_cb`, then schedules firmware work. Firmware completion calls `qtnf_pcie_fw_boot_done`, which marks boot done, attaches core, and registers debugfs entries. Remove cancels firmware work, detaches core if attached, tears down NAPI/tasklet/workqueue/debugfs/IPC, and calls the chip-specific remove callback.

## Dependencies
The file depends on Linux PCI, MSI/INTx, DMA mask, netdevice, workqueue, completion, debugfs, and seq_file APIs. Local dependencies include `pcie_priv.h`, `bus.h`, `shm_ipc.h`, `core.h`, `debug.h`, `util.h`, and `qtn_hw_ids.h`.

## Integration Points
Chip-specific files provide allocators and callbacks for Pearl and Topaz. `qtnf_core_attach` is called only after firmware reports QLINK readiness. Control-plane commands flow through `qtnf_pcie_control_tx` into shared-memory IPC. Debugfs entries from this file are supplemented by chip-specific entries after firmware boot.

## Risks
Probe has many staged resources and must unwind correctly on failures. Control TX marks firmware dead on IPC timeout. MSI fallback to legacy INTx changes interrupt behavior. BAR mapping and chip ID interpretation are hardware-critical. Firmware work holds a device reference that must be released by chip-specific handlers.

## Test/Build Signals
This snapshot shows a duplicated parameter in `qtnf_pcie_init_shm_ipc`, which is a compile blocker if present. Build with PCIe qtnfmac enabled and both chip allocators linked. Runtime signals include correct chip identification, BAR map logs, DMA mask selection, MSI/INTx mode, successful firmware boot, debugfs files, and clean unbind/remove without pending work.
