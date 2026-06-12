# Research: sources/linux/drivers/crypto/intel/qat/qat_c3xxx/adf_drv.c

## Purpose
This file is the legacy-style PCI PF driver for the C3xxx family. It validates the matched PCI ID, allocates device state on the local NUMA node, installs family hw-data through `adf_init_hw_data_c3xxx`, maps BARs manually, and relies on the common `adf_dev_up()` path for the real runtime bring-up.

## Important APIs/Data Structures
The main structures are `adf_accel_dev`, `adf_accel_pci`, and `adf_hw_device_data`. Important APIs are the device manager, config store, debugfs hooks, `pci_iomap()`, `dma_set_mask_and_coherent()`, and the family hw-data init/cleanup functions.

## Control Flow
Probe validates device ID and NUMA, allocates accelerator state, registers it with the manager, initializes family hw-data, reads revision/fuse/strap state, derives masks and SKU, creates config storage, enables PCI and DMA, requests regions, maps BARs, saves PCI state, initializes debugfs, and finally calls `adf_dev_up(accel_dev, true)`. Remove and error paths unwind those allocations explicitly; this file uses manual `kzalloc_node()`, `pci_enable_device()`, `pci_request_regions()`, and explicit BAR unmap/release on failure and remove.

## Dependencies
It depends on the common QAT lifecycle code plus the family hw-data source for constants, firmware names, and callback population.

## Integration Points
It is the handoff point from PCI discovery into the shared runtime, AER, and SR-IOV infrastructure used by the rest of the driver stack.

## Risks
Manual resource management is the biggest risk: any mismatch between probe order and cleanup order can leak BAR mappings or stale manager state. The fuse and strap logic also drives every later capability and queue decision.

## Test/Build Signals
Signals are module init/exit registration, probe success/failure messages, and clean interaction with `adf_dev_up()`/`adf_dev_down()`. There are no self-tests.
