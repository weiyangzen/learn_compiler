# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/pci.h

## Purpose
This NVKM subdevice header declares the public interface for PCI config-space access, ROM shadowing, MSI rearm, and PCIe link control. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvkm_pci`, `nvkm_pci_func`, `nvkm_subdev`, `pci_dev`, `agp_bridge_data`, `nvkm_device`.
- Enums: `nvkm_pcie_speed`, `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_pci_rd32`, `nvkm_pci_wr08`, `nvkm_pci_wr32`, `nvkm_pci_mask`, `nvkm_pci_rom_shadow`, `nvkm_pci_msi_rearm`, `nv04_pci_new`, `nv40_pci_new`, `nv46_pci_new`, `nv4c_pci_new`, `g84_pci_new`, `g92_pci_new`, `g94_pci_new`, `gf100_pci_new`, `gf106_pci_new`, `gk104_pci_new`, `gp100_pci_new`, `gh100_pci_new`, `nvkm_pcie_set_link`.
- Macros/constants: `__NVKM_PCI_H__`.

## Control Flow
This header defines subdevice lifecycle and helper operations for PCI config-space access, ROM shadowing, MSI rearm, and PCIe link control. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership; Linux platform/PCI/ACPI device APIs.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need PCI config-space access, ROM shadowing, MSI rearm, and PCIe link control. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when PCI config-space access, ROM shadowing, MSI rearm, and PCIe link control may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv04_pci_new`, `nv40_pci_new`, `nv46_pci_new`, `nv4c_pci_new`, `g84_pci_new`, `g92_pci_new`, `g94_pci_new`, `gf100_pci_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
