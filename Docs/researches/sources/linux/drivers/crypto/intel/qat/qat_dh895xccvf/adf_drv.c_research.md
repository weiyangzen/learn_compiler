# Research: sources/linux/drivers/crypto/intel/qat/qat_dh895xccvf/adf_drv.c

## Purpose
This file is the PCI virtual-function driver for DH895xCC QAT VFs. It performs VF-specific probe and teardown, links the VF to its parent PF in the device manager, maps VF BARs, initializes completion state for PF messaging, and starts the VF-side QAT core.

## Important APIs / Data Structures
- `adf_probe()` allocates and initializes the VF accelerator object.
- `adf_cleanup_accel()` and `adf_cleanup_pci_dev()` implement staged cleanup and also remove the VF from the PF-linked device manager view.
- `adf_remove()` flushes VF workqueues before shutdown and cleanup.
- Module init/exit register and unregister the VF `pci_driver`, with exit also calling `adf_clean_vf_map(true)`.

## Control Flow
Probe validates the VF PCI ID, allocates `adf_accel_dev`, marks it as `is_vf`, looks up the PF accelerator via `pdev->physfn`, and registers itself in the device manager under that PF. It then allocates VF hardware data, creates device config state, enables PCI and DMA, maps BARs, initializes `vf.msg_received`, enables debugfs, and brings the device up through `adf_dev_up(accel_dev, false)`. Remove flushes pending VF work, stops the device, removes config/debugfs/device-manager state, releases PCI resources, and frees memory.

## Dependencies
- ADF device manager, config, debugfs, VF workqueue helpers, and PF/VF communication support.
- VF hardware-data implementation from `adf_dh895xccvf_hw_data.c`.
- PCI and DMA core infrastructure.

## Integration Points
- Connects VF hardware to the common QAT service stack while preserving linkage to the PF.
- Uses PF/VF messaging completion state that other VF control paths depend on.

## Risks
- PF lookup must succeed and remain coherent; stale PF/VF relationships would break cleanup or message routing.
- Workqueue flushing before removal is critical because VF control paths can outlive normal probe/remove timing.

## Test / Build Signals
- Successful probe means the VF reaches `adf_dev_up()` and can exchange PF/VF messages.
- Exit-time `adf_clean_vf_map(true)` is an important cleanup signal for multi-VF environments.
