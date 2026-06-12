# Research: sources/linux/drivers/crypto/intel/qat/qat_420xx/adf_drv.c

## Purpose
This file is the PCI probe/remove entry point for the 420xx PF driver. It allocates `adf_accel_dev` and `adf_hw_device_data`, maps the device BARs, seeds family hw-data through `adf_init_hw_data_420xx`, and then hands startup to the common `adf_dev_up()` path.

## Important APIs/Data Structures
The important structures are `pci_device_id`, `adf_accel_dev`, `adf_accel_pci`, and `adf_hw_device_data`. The key APIs are `adf_devmgr_add_dev()`, `adf_cfg_dev_add()`, `adf_dbgfs_init()`, `adf_dev_up()`, `adf_dev_down()`, and the family hw-data init/cleanup hooks.

## Control Flow
Probe validates NUMA placement, allocates state, reads revision and fuse data, derives accelerator/AE masks through hw-data callbacks, creates config storage, enables PCI and DMA, maps BARs, saves PCI state, initializes persistent debugfs, and finally calls `adf_dev_up(accel_dev, true)` followed by sysfs setup. Remove and shutdown reverse that through `adf_dev_down()` and cleanup helpers.

## Dependencies
It depends on the common device manager, config store, debugfs, and generic gen4 helpers, plus the family-local hw-data header for firmware names and callback population.

## Integration Points
It is the bridge from a raw PCI function to the shared QAT lifecycle. The `pci_driver` also wires the family into common AER and SR-IOV handling through `adf_err_handler` and `adf_sriov_configure`.

## Risks
The biggest risks are incorrect fuse interpretation and BAR mapping assumptions, because both directly affect whether the common layer sees a valid engine/capability layout. Error unwinding also depends on the cleanup order staying aligned with probe order.

## Test/Build Signals
Signals are module metadata, successful probe logs, and explicit failures for NUMA, DMA, capability, or BAR setup problems. There are no self-tests in the file.
