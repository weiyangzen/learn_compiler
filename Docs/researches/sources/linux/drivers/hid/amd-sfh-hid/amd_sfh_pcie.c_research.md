# Research: sources/linux/drivers/hid/amd-sfh-hid/amd_sfh_pcie.c

## Purpose
This file is the PCI driver and hardware command layer for AMD MP2/SFH devices. It probes PCI IDs, maps MMIO, selects operation tables, manages interrupts and power transitions, exposes HPD sysfs state for SFH 1.1, and starts HID client initialization asynchronously.

## Important APIs/Data Structures
- `amd_mp2_pci_probe()`, `amd_sfh_remove()`, and `amd_sfh_shutdown()` are the PCI lifecycle entry points.
- `amd_sfh_ops` and `amd_sfh_ops_v2` implement legacy and v2 command protocols.
- `mp2_select_ops()` chooses ops based on `mp2_acs`.
- `amd_mp2_get_sensor_num()` converts active sensor bitmasks to sensor IDs.
- `amd_sfh_irq_init_v2()`, `amd_sfh_clear_intr_v2()`, and `amd_sfh_irq_handler()` manage interrupts.
- `hpd_show()`/`hpd_store()` expose a sysfs toggle when SFH 1.1 HPD is present.

## Control Flow
Probe rejects DMI-blocked systems, enables the PCI device, maps BAR 2, configures DMA, allocates client state and a mutex, then either schedules `sfh1_1_init_work()` for MP2 1.1 or selects legacy/v2 ops and schedules `sfh_init_work()`. Work items initialize HID clients and mark `init_done`. PM callbacks flush work and call installed suspend/resume ops.

## Dependencies
The file depends on PCI, DMA, DMI quirks, MMIO accessors, interrupts, workqueue helpers, and SFH 1.1 initialization. It also relies on descriptor/client code through `amd_sfh_hid_client_init()`.

## Integration Points
This is the module entry point registered with `module_pci_driver()`. It installs the `amd_mp2_ops` callbacks that other AMD SFH files use for sensor commands and cleanup.

## Risks
Firmware command/response timing is hardware-sensitive. DMI overrides can hide or alter sensors. Probe is asynchronous, so remove/shutdown/PM paths must flush work before touching initialized state.

## Test/Build Signals
Build with `CONFIG_AMD_SFH_HID`. Runtime signals include PCI binding to AMD MP2 IDs, successful BAR mapping, interrupt registration, sensor discovery logs, HID devices appearing, HPD sysfs visibility on SFH 1.1, and suspend/resume recovery.
