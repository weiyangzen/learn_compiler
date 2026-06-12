# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/pci/priv.h

## Purpose
Defines the private PCI subdevice function-table contract and shared helper prototypes for nouveau PCI implementations.

## Important APIs/Data Structures
Defines `nvkm_pci(p)` container macro, `nvkm_pci_new_`, and `struct nvkm_pci_func`. The function table contains config aperture metadata, optional init/MSI hooks, and nested PCIe callbacks.

## Control Flow
No runtime control flow. The table shape controls what `base.c` and `pcie.c` call for each chip.

## Dependencies
Includes public `<subdev/pci.h>` for subsystem types and speed enum definitions.

## Integration Points
Included by every PCI C file in this subset. Prototypes expose cross-generation helpers such as G84/GF100 PCIe operations and NV40/NV46 MSI rearm callbacks.

## Risks
Function-table fields are optional, so callers must check for NULL before use. Prototype changes can break many chip files at once.

## Test/Build Signals
Compilation of all PCI objects validates the shared private interface. Runtime signals are indirect through PCIe init and MSI behavior.
