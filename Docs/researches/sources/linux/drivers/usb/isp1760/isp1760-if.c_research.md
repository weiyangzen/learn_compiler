# Research: sources/linux/drivers/usb/isp1760/isp1760-if.c

## Purpose
Provides platform, OpenFirmware, and optional PCI glue for the ISP1760 core driver. It discovers resources, translates firmware properties into `devflags`, initializes PCI bridge access when present, and calls the common registration API.

## Important APIs/Data Structures
Platform entry points are `isp1760_plat_probe()` and `isp1760_plat_remove()`. Optional PCI entry points are `isp1761_pci_probe()`, `isp1761_pci_remove()`, `isp1761_pci_shutdown()`, and helper `isp1761_pci_init()`. Match tables are `isp1760_of_match` and `isp1760_plx`. Module init/exit register the platform driver and optional PCI driver.

## Control Flow
Module init initializes HCD kmem caches, registers the platform driver, and optionally registers the PCI driver. Platform probe obtains the memory resource and IRQ, reads IRQ trigger flags, parses OF compatible strings and properties (`bus-width`, `analog-oc`, `dack-polarity`, `dreq-polarity`, and USB dr_mode), then calls `isp1760_register()`. PCI probe enables the device, validates scratch access through the PLX bridge resource, configures PLX interrupt forwarding, sets bus mastering, and registers the core against PCI resource 3.

## Dependencies
Depends on platform devices, OF helpers, IRQ trigger helpers, USB OTG dr_mode parsing, resource APIs, and optional PCI support under `CONFIG_USB_PCI`. It consumes flag definitions and core registration APIs from `isp1760-core.h`.

## Integration Points
This file is the external bus-facing entry point for the ISP1760 module. OF compatibles `nxp,usb-isp1760`, `nxp,usb-isp1761`, and `nxp,usb-isp1763` select chip behavior that the core and role drivers later consume.

## Risks
Platform probe requires OF data and returns `-ENXIO` without it, so non-DT platform data is not supported here. PCI initialization uses low-level resource request/ioremap cycles and scratch polling before core registration. Bus-width and peripheral-mode flags directly affect hardware mode control, so incorrect firmware properties can make the controller inaccessible or select the wrong role.

## Test/Build Signals
Build signals include optional PCI compilation and successful module init when at least one bus driver registers. Runtime signals include PLX scratch mismatch errors, missing platform data errors, invalid IRQ/resource failures, and the `ISP1760 USB device initialised` info log.
