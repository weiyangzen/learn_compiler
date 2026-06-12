# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/pci/agp.c

## Purpose
Implements AGP support for nouveau PCI devices when AGP is enabled. It configures bridge mode, handles quirks, resets AGP state before VBIOS init, acquires/releases the AGP backend, and manages write-combining ranges.

## Important APIs/Data Structures
Exports `nvkm_agp_ctor`, `nvkm_agp_dtor`, `nvkm_agp_preinit`, `nvkm_agp_init`, and `nvkm_agp_fini`. Uses `struct nvkm_device_agp_quirk` and the `nvkm_pci.agp` fields.

## Control Flow
Constructor reads bridge info, applies platform/user `NvAGP` options and chipset quirks, disables problematic fast writes, and adds an MTRR/WC mapping. Preinit disables fast writes, bus mastering, AGP, resets selected engines, and restores busmastering. Init acquires backend and enables AGP mode; fini releases it.

## Dependencies
Compiled only through `agp.h` when AGP support is available. Depends on Linux AGP backend APIs, PCI IDs, core option parsing, and MMIO helpers.

## Integration Points
Called from `base.c` PCI lifecycle when `device->type == NVKM_DEVICE_AGP` and a bridge exists.

## Risks
AGP mode quirks are hardware-specific; wrong mode can lock up legacy systems. Preinit toggles engine reset bits and PCI command state, so ordering matters.

## Test/Build Signals
Build depends on `CONFIG_AGP`. Runtime signals include AGP bridge acquisition, mode logs, no backend acquire errors, and stable DEVINIT execution on AGP cards.
