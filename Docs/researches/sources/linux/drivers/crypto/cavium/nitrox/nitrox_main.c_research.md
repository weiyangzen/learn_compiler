# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_main.c

## Purpose
This file is the PCI entry point for the Cavium Nitrox CNN55XX physical-function driver. It owns device discovery, BAR mapping, firmware loading, software and hardware initialization, device list registration, crypto registration, and teardown on remove or shutdown.

## Important APIs/Data Structures
- `struct ucode`: interprets the on-disk firmware header and code payload for SE/AE microcode images.
- Global device registry: `ndevlist`, `devlist_lock`, `num_devices`, plus `nitrox_add_to_devlist`, `nitrox_remove_from_devlist`, `nitrox_get_first_device`, and `nitrox_put_device`.
- PCI callbacks: `nitrox_probe`, `nitrox_remove`, `nitrox_shutdown`, and `nitrox_sriov_configure` via `struct pci_driver nitrox_driver`.
- Firmware helpers: `write_to_ucd_unit` and `nitrox_load_fw`.
- Initialization helpers: `nitrox_pf_sw_init`, `nitrox_pf_sw_cleanup`, `nitrox_bist_check`, `nitrox_pf_hw_init`.

## Control Flow
`nitrox_probe` enables the PCI function, forces an FLR reset, negotiates a 64-bit or 32-bit DMA mask, claims BAR memory, allocates `struct nitrox_device`, maps BAR0, sizes command queues from online CPUs, initializes software resources and interrupts, validates hardware through BIST, configures major hardware blocks, loads both SE and AE firmware images into UCD memory, initializes debugfs/statistics, marks the device ready, and finally registers crypto algorithms. Any failure unwinds in reverse order.

`nitrox_load_fw` loads `cnn55xx_se.fw` first and `cnn55xx_ae.fw` second, validates code size against the device block limits, copies firmware version strings into `ndev->hw.fw_name`, writes the image into fixed UCD blocks, and programs the per-core firmware block selectors and execution masks.

`nitrox_remove` flips the device state to not-ready, removes it from the global list, disables SR-IOV, unregisters the crypto layer and debugfs, frees software resources, unmaps BAR space, and disables PCI resources. `nitrox_shutdown` is a minimal resource release path without the full logical teardown.

## Dependencies
- Linux PCI, DMA, firmware, list, mutex, and module subsystems.
- Nitrox internal layers from `nitrox_dev.h`, `nitrox_common.h`, `nitrox_csr.h`, `nitrox_hal.h`, `nitrox_isr.h`, and `nitrox_debugfs.h`.
- Firmware files `cavium/cnn55xx_se.fw` and `cavium/cnn55xx_ae.fw`.

## Integration Points
- Supplies `nitrox_get_first_device`/`nitrox_put_device`, which the crypto front-end uses to bind transforms to a ready device.
- Delegates interrupt setup to `nitrox_register_interrupts` and hardware block programming to HAL helpers such as `nitrox_config_aqm_unit` and `nitrox_config_nps_pkt_unit`.
- Connects SR-IOV control to `nitrox_sriov_configure`.
- Registers the accelerator with the kernel crypto API through `nitrox_crypto_register`.

## Risks
- Firmware load failures leave the device unusable; the driver hard-depends on correctly formatted external firmware.
- The driver only returns the first ready device from the global list, so higher layers implicitly rely on list ordering rather than load balancing.
- `nitrox_remove` aborts if the refcount is not back to one; leaked device references can block teardown.
- Hardware initialization order matters: BIST, unit configuration, firmware load, and EMU configuration are tightly coupled.

## Test/Build Signals
- Build signals: `module_pci_driver`, `MODULE_DEVICE_TABLE`, firmware declarations, and the `module_param` queue-length knob indicate standard kernel module integration.
- Runtime signals: probe logs driver version and firmware loads, BIST failure, DMA-mask negotiation, and ready/not-ready state transitions.
- Validation cues: successful probe requires firmware presence, interrupt registration, and `nitrox_crypto_register`; remove exercises SR-IOV disable and crypto/debugfs cleanup paths.
