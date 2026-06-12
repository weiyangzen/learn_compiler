# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/pci/base.c

## Purpose
Provides the common PCI subdevice lifecycle, config-space access wrappers, MSI enable/rearm policy, AGP/PCIe initialization, and shared constructor for chip-specific PCI function tables.

## Important APIs/Data Structures
Exports `nvkm_pci_msi_rearm`, `nvkm_pci_rd32`, `nvkm_pci_wr08`, `nvkm_pci_wr32`, `nvkm_pci_mask`, `nvkm_pci_rom_shadow`, and `nvkm_pci_new_`. Uses `struct nvkm_pci_func` from `priv.h`.

## Control Flow
Constructor allocates `nvkm_pci`, stores chip function table and Linux `pci_dev`, initializes link state, sets up AGP if needed, decides MSI defaults with chipset exceptions and `NvMSI`, and enables MSI if supported. Lifecycle callbacks run AGP preinit/init/fini or PCIe oneinit/init, then chip-specific init and MSI rearm.

## Dependencies
Depends on private PCI/AGP headers, core option parsing, Linux PCI MSI APIs, and device PCI accessor callbacks.

## Integration Points
All chip-specific `*_pci_new` functions delegate here. Other subsystems call config access wrappers and global MSI rearm through the device.

## Risks
MSI enablement has hardware and endian exceptions. AGP and PCIe branches are mutually exclusive after AGP bridge detection. A missing `msi_rearm` disables MSI even if the platform supports it.

## Test/Build Signals
Build validates all chip function tables. Runtime signals include MSI enabled logs, PCIe speed setup, AGP acquisition on AGP systems, and correct ROM shadow bit toggling.
