# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/device/pci.c

## Purpose
This file implements PCI/AGP/PCIe NVKM device creation and contains the NVIDIA PCI ID/subsystem-name/quirk tables used to name devices and apply board-specific fixes.

## Important APIs/Data Structures
- `struct nvkm_device_pci_device` maps PCI device IDs to names and optional subsystem vendor tables.
- `struct nvkm_device_pci_vendor` maps subsystem vendor/device IDs to override names and `struct nvkm_device_quirk` values.
- `nvkm_device_pci_func` supplies transport callbacks for resource address/size, IRQ, preinit/fini, destructor, and CPU coherence.
- `nvkm_device_pci_new()` is the main constructor.

## Control Flow
The constructor enables the PCI device, searches the NVIDIA device table and optional subsystem table for a name and quirk, allocates `struct nvkm_device_pci`, derives the NVKM device type from PCIe/AGP capabilities, creates a stable handle from domain/bus/slot/function, and calls `nvkm_device_ctor()`. After construction, it chooses a DMA mask from the MMU subdev unless AGP forces 32-bit DMA, falling back to 32-bit on failure. Suspend fini disables the PCI device for suspend states, and preinit re-enables it on resume.

## Dependencies
The file depends on `<core/pci.h>`, `priv.h`, Linux PCI resource and DMA APIs, and the shared device constructor in `base.c`.

## Integration Points
The DRM PCI probe path calls `nvkm_device_pci_new()`. `base.c` calls back through `nvkm_device_pci_func` for BAR0/FB/INST resource mapping and IRQ discovery. Board quirks flow into the core device via the constructor.

## Risks
The ID tables are large and manually curated; wrong names are low-risk, but wrong quirks can affect display routing. BAR index computation depends on whether previous BARs are 64-bit. Failure after `nvkm_device_ctor()` must rely on higher-level cleanup to avoid leaving enabled PCI state.

## Test/Build Signals
Build validates table syntax and transport callbacks. Runtime signals include correct device names, BAR sizes, IRQ number, DMA mask selection, suspend/resume re-enable behavior, and quirk effects on affected boards.
