# Research: sources/linux/drivers/pci/controller/pcie-iproc.h

## Purpose
This header defines the shared Broadcom iProc PCIe controller contract used by the platform wrapper, BCMA wrapper, common host implementation, and optional MSI implementation. It centralizes interface type enumeration, address-window metadata, controller state, and public setup/removal/MSI function declarations.

## Important APIs/Data Structures
`enum iproc_pcie_type` distinguishes PAXB BCMA, PAXB, PAXB v2, PAXC, and PAXC v2 controllers. `struct iproc_pcie_ob` records outbound AXI offset and window count. `struct iproc_pcie_ib` records inbound region count. `struct iproc_pcie` is the shared controller object: device, type, register offsets, MMIO base and physical base, memory resource, optional PHY, legacy IRQ mapper, endpoint/internal flags, config-read quirks, APB error disable capability, capability fixup state, outbound/inbound mapping descriptors, MSI steering need, and internal MSI pointer.

Public declarations are `iproc_pcie_setup()`, `iproc_pcie_remove()`, `iproc_pcie_shutdown()`, `iproc_msi_init()`, and `iproc_msi_exit()`. When `CONFIG_PCIE_IPROC_MSI` is disabled, MSI declarations become inline stubs returning `-ENODEV` or doing nothing.

## Control Flow
The header itself has no runtime flow, but it defines the data flow used by wrappers: wrappers allocate `struct iproc_pcie` as host bridge private data, fill fields such as `dev`, `type`, `base`, `base_addr`, mapping flags, and PHY, then call `iproc_pcie_setup()`. The common driver populates `reg_offsets`, mapping tables, and quirk booleans based on `type`, and may store an allocated `struct iproc_msi` in `pcie->msi`.

## Dependencies
The header depends on Linux PCI/PHY type declarations via the including C files; it forward-declares the iProc-specific mapping and MSI structures to avoid exposing common-driver internals. The MSI API depends on `CONFIG_PCIE_IPROC_MSI`.

## Integration Points
`pcie-iproc-platform.c` and `pcie-iproc-bcma.c` are direct producers of `struct iproc_pcie`. `pcie-iproc.c` is the main consumer and mutator. `pcie-iproc-msi.c` consumes the same state to access the controller base, type, base address, and device. The `map_irq` callback plugs wrapper-specific legacy IRQ routing into PCI host bridge setup.

## Risks
Because `struct iproc_pcie` crosses module boundaries, field semantics must remain synchronized across all iProc files. Boolean feature flags such as `need_ob_cfg`, `need_ib_cfg`, `need_msi_steer`, `iproc_cfg_read`, and `rej_unconfig_pf` are interpreted in the common driver and can break setup if wrappers set them inconsistently. MSI stubs mean callers must treat `-ENODEV` as a valid fallback path.

## Test/Build Signals
Build signals include successful compilation both with and without `CONFIG_PCIE_IPROC_MSI`. Integration tests should verify that platform and BCMA wrappers can share the same common setup path and that MSI-disabled builds still link because the inline stubs satisfy common-driver calls.
