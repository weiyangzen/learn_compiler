# Research: sources/linux/drivers/ntb/hw/amd/ntb_hw_amd.c

## Purpose
This file implements the AMD/Hygon PCIe NTB hardware driver. It maps AMD NTB registers, exposes memory windows, doorbells, scratchpads, link state, debugfs information, and interrupt handling through the NTB core.

## Important APIs/Data Structures
The core hardware object is `struct amd_ntb_dev` from `ntb_hw_amd.h`, embedded with `struct ntb_dev`. `amd_ntb_ops` implements the NTB hardware operations for memory windows, link control, doorbells, scratchpads, and peer access. `dev_data[]` describes per-PCI-ID memory window count, BAR index base, and endpoint flag. `amd_ntb_vec` connects MSI-X vectors back to the device.

## Control Flow
PCI probe allocates `amd_ntb_dev`, attaches the per-ID `ntb_dev_data`, initializes `ntb` fields, enables the PCI device, requests regions, sets DMA mask, maps BAR0, derives peer MMIO as an offset from self MMIO, determines topology from `AMD_SIDEINFO_OFFSET`, initializes NTB capabilities, initializes interrupts, sets side-info ready state, polls link, initializes debugfs, and registers the NTB device.

NTB operation callbacks provide memory-window alignment and translation programming, peer memory-window physical address reporting, link status/control, doorbell mask/read/clear/set, peer doorbell set, and scratchpad reads/writes. Link detection combines PCIe link status, peer event bits, and peer side-info readiness. A delayed heartbeat periodically polls peer readiness and emits link events until the link is considered up.

Interrupt setup prefers MSI-X, falls back to MSI, then INTx. Interrupt dispatch sends event vectors to `amd_handle_event()` and doorbell vectors to `amd_handle_db_event()` plus `ntb_db_event()`. Event handling records peer reset/power/link status, acknowledges SMU bits, schedules heartbeat polling, and emits `ntb_link_event()`. One reserved high doorbell bit signals peer driver unload.

Remove/shutdown clear side-info readiness, notify the peer via the reserved doorbell bit, unregister the NTB device, remove debugfs, cancel heartbeat/deinitialize interrupts, deinitialize PCI resources, and free the device.

## Dependencies
This file depends on PCI, MSI/MSI-X/INTx IRQ APIs, debugfs, delayed work, ACPI include availability, DMA mask APIs, the NTB core, and AMD register definitions from `ntb_hw_amd.h`.

## Integration Points
It registers a PCI driver with AMD/Hygon PCI IDs and registers each detected device with `ntb_register_device()`. NTB clients interact through `amd_ntb_ops`; client notifications flow through `ntb_link_event()` and `ntb_db_event()`. Debug information is exposed under a `debugfs` directory named from `KBUILD_MODNAME`.

## Risks
Register programming is sensitive to topology and BAR mapping. `ndev_mw_to_bar()` and vector/index checks use `>` where `>=` may be expected, so out-of-range boundary behavior deserves attention. MSI-X setup requires at least 16 vectors due to hardware limitation and otherwise falls back. Doorbell count is reduced by one to reserve an unload notification bit, so clients must use the adjusted valid mask. Link state combines events and side-info registers, so missed peer cleanup can require heartbeat polling to recover.

## Test/Build Signals
Build requires `CONFIG_NTB_AMD`, x86_64, PCI, and NTB core. Runtime signals include PCI probe on listed AMD/Hygon IDs, successful BAR0 mapping, interrupt mode selection, `NTB device registered`, debugfs `info` output, link up/down notifications, scratchpad read/write, doorbell delivery, memory-window translation verification, peer unload notification, remove/shutdown cleanup, and fallback from MSI-X to MSI/INTx.
