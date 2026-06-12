# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7603/soc.c

## Purpose
This file is the platform/SoC bus glue for MT7628 WMAC devices using the mt7603 core. It binds Open Firmware compatible `"mediatek,mt7628-wmac"` devices, maps platform MMIO resources, requests the platform IRQ, allocates the common mt7603 device object, and delegates core registration.

## Important APIs/Data Structures
`mt76_wmac_probe()` is the platform attach callback. `mt76_wmac_remove()` is the detach callback. `of_wmac_match` defines the device-tree compatible string. `struct platform_driver mt76_wmac_driver` publishes the driver callbacks and OF match table.

The probe path uses `platform_get_irq()`, `devm_platform_ioremap_resource()`, `mt76_alloc_device()`, `mt76_mmio_init()`, `mt76_rr()`, `mt76_wr()`, `devm_request_irq()`, and `mt7603_register_device()`.

## Control Flow
Probe obtains IRQ 0 and maps resource 0. It allocates a mt76-backed `struct mt7603_dev`, initializes MMIO, reads chip/revision registers, logs the ASIC revision, masks interrupts, requests the shared IRQ, and calls `mt7603_register_device()`. On failures after allocation, it frees the mt76 device and returns the error.

Remove fetches the `mt76_dev` from platform driver data, derives `struct mt7603_dev`, and calls `mt7603_unregister_device()`.

## Dependencies
The file depends on Linux platform-device, OF module metadata, kernel, and module APIs plus `mt7603.h`. It relies on common mt76 MMIO/device helpers and common mt7603 IRQ/register/unregister logic.

## Integration Points
The OF match table connects device-tree nodes to this platform driver. `MODULE_FIRMWARE()` declares MT7628 E1/E2 firmware dependencies. The common mt7603 registration path is shared with PCI, while bus-specific resource discovery and IRQ acquisition stay local to this file.

## Risks
The code assumes one MMIO resource and one IRQ in the platform device. It uses shared IRQ flags, so the common handler must tolerate spurious interrupts. Since this is SoC glue, device-tree resource errors surface as probe failures rather than driver-level fallback.

## Test/Build Signals
Build signals include successful compilation with platform and OF support and module firmware metadata for MT7628 firmware names. Runtime signals include device-tree matching, `ASIC revision` logging, successful IRQ request, common registration success, firmware load, and clean unregistration during platform remove.
