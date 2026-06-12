# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/pci/nv4c.c

## Purpose
Defines a minimal NV4C PCI function table using the common `0x088000` config aperture.

## Important APIs/Data Structures
Exports `nv4c_pci_new`. Static `nv4c_pci_func` sets only config aperture and size.

## Control Flow
No chip-specific init, MSI, or PCIe callbacks are provided. Construction delegates to `nvkm_pci_new_`.

## Dependencies
Depends on private PCI definitions and common constructor.

## Integration Points
Used by NV4C-class chipset initialization.

## Risks
Feature absence is intentional; generic code must handle missing PCIe/MSI hooks.

## Test/Build Signals
Runtime signal is correct config-space access through the shared `0x088000` aperture.
