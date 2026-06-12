# Research: sources/linux/drivers/crypto/intel/qat/qat_dh895xcc/adf_drv.c

## Purpose
This file is the PCI physical-function driver for Intel DH895xCC QAT hardware. It probes the device, allocates accelerator state, maps BARs, initializes hardware-data and config tables, brings the device up, and tears it down on remove or shutdown.

## Important APIs / Data Structures
- `adf_probe()` is the main PCI bring-up path.
- `adf_cleanup_accel()` and `adf_cleanup_pci_dev()` implement staged teardown.
- `adf_remove()` and `adf_shutdown()` handle runtime and system shutdown cleanup.
- The file registers `struct pci_driver adf_driver` with SR-IOV and PCI error-handler hooks supplied externally.

## Control Flow
Module init requests the common `intel_qat` module and registers the PCI driver. Probe validates the device ID and NUMA placement, allocates `adf_accel_dev` and `adf_hw_device_data`, registers the device with the QAT device manager, reads revision and fuse data, builds config tables, enables PCI and DMA, requests and maps memory BARs, initializes debugfs, and finally calls `adf_dev_up(accel_dev, true)`. Remove calls `adf_dev_down()`, unmaps resources, removes config/debugfs/device-manager entries, disables PCI resources, and frees the accelerator object. Shutdown only brings the device down.

## Dependencies
- Core ADF infrastructure: device manager, config, debugfs, SR-IOV, and error handling.
- Device-specific hardware-data initializer from `adf_dh895xcc_hw_data.c`.
- PCI, DMA, and Linux module infrastructure.

## Integration Points
- Entry point that binds the generic QAT core to concrete DH895xCC PF hardware.
- Consumes firmware filenames indirectly through hardware data and exposes them as module firmware requirements.

## Risks
- Probe has many staged resources; failures require precise unwind ordering.
- NUMA rejection is deliberate and can surprise deployments where the accelerator sits on a memoryless node.
- BAR ordering assumptions depend on the hardware-data definitions staying correct.

## Test / Build Signals
- Module metadata declares firmware dependencies and imports the `CRYPTO_QAT` namespace.
- Successful validation means probe reaches `adf_dev_up()` and remove/shutdown paths release all resources cleanly.
- Negative-path testing should cover PCI enable failure, DMA-mask failure, BAR mapping failure, and no-engine fuse cases.
