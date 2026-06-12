# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_lld.c

## Purpose
Implements the PCI lower-layer driver and auxiliary-device bridge. It maps BARs, initializes PCI/DMA state, creates the core `hinic3_hwdev`, attaches supported service auxiliary devices, and unregisters everything on remove/shutdown.

## Important APIs/Data Structures
Exports `hinic3_lld_init()`, `hinic3_lld_exit()`, `hinic3_adev_get_hwdev()`, `hinic3_adev_event_register()`, and `hinic3_adev_event_unregister()`. Internal `hinic3_adev_devices` maps service types to auxiliary names. PCI BAR constants distinguish VF/PF CFG, interrupt, management, and doorbell BARs.

## Control Flow
PCI probe allocates a `hinic3_pcidev`, enables the device, requests regions, sets bus master and DMA mask, maps BARs, initializes the hardware device, syncs time for PFs, sets BDF context for PFs, and attaches auxiliary services supported by capabilities. Remove detaches services, frees HWDEV, unmaps BARs, and releases PCI resources. Shutdown disables the PCI device and marks APIs stopped when state exists.

## Dependencies
Depends on PCI, auxiliary bus, iopoll/read-poll helpers, hardware config/common/HWIF/HWDEV APIs, management flush helpers, and the PCI ID table.

## Integration Points
`hinic3_main.c` registers the NIC auxiliary driver whose ID matches `HINIC3_NIC_DRV_NAME ".nic"`. Auxiliary event registration lets NIC code receive events from lower-layer firmware paths. `hinic3_hwdev.c` consumes BAR mappings stored in `hinic3_pcidev`.

## Risks
Auxiliary detach uses a state bit and polling to coordinate event activity; timeout behavior still proceeds with delete/uninit. BAR mapping differs for VF/PF, especially MGMT BAR absence for VF. Shutdown calls `pci_disable_device()` before API stop, so any later MMIO must be avoided.

## Test/Build Signals
PCI probe/remove, PF/VF probe, SR-IOV configure, module unload, and shutdown paths are key tests. Build depends on auxiliary bus and `pci_sriov_configure_simple` availability.
