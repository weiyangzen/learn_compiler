# Research: sources/linux/drivers/crypto/intel/qat/qat_c3xxxvf/adf_drv.c

## Purpose
This file is the virtual-function PCI driver for the C3xxx VF family. It attaches the VF to its PF in the common device manager, installs VF-specific hw-data through `adf_init_hw_data_c3xxxiov`, maps the VF-visible BARs, initializes PF/VF message completion state, and starts the shared runtime in VF mode.

## Important APIs/Data Structures
The important structures are `adf_accel_dev`, `adf_accel_pci`, the PF pointer obtained from `pdev->physfn`, and the `vf.msg_received` completion used for VF2PF message exchange. Key APIs are `adf_devmgr_add_dev()`, `adf_cfg_dev_add()`, `pci_iomap()`, `adf_dbgfs_init()`, `adf_dev_up()`, and `adf_flush_vf_wq()`.

## Control Flow
Probe allocates the VF state, marks `is_vf`, locates the PF device, registers the VF with the manager, initializes VF hw-data, creates config storage, enables PCI and DMA, requests and maps BARs, sets bus mastering, initializes the message completion, and calls `adf_dev_up(accel_dev, false)`. Remove drains VF work, stops the device, removes it from the manager relative to the PF, unmaps BARs, disables PCI, and frees the allocations.

## Dependencies
It depends on common manager/config/debugfs/runtime code plus PF/VF messaging support supplied indirectly by the VF hw-data callbacks.

## Integration Points
It is the bridge between a VF PCI function and the PF-owned control plane. Most management behavior is delegated to PF/VF protocol handlers rather than local PF-style admin logic.

## Risks
The main risk is implicit dependence on PF state: the VF runtime is thin and assumes the PF-side protocol, IDs, and workqueues are all coherent. Misordered attach/detach behavior can surface as manager or message-routing bugs.

## Test/Build Signals
Signals are clean VF probe/remove behavior, successful `adf_dev_up()` in VF mode, and drained VF workqueues on teardown. There are no self-tests.
