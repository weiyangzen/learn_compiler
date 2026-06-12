# Research: sources/linux/arch/powerpc/sysdev/indirect_pci.c

## Purpose
Provides a reusable indirect PCI configuration-space access implementation for host bridges that expose separate address/data windows instead of direct ECAM-style config space.

## Important APIs/Data Structures
The main functions are `__indirect_read_config()`, `indirect_read_config()`, `indirect_write_config()`, and `setup_indirect_pci()`. The central runtime object is `struct pci_controller`, whose `cfg_addr`, `cfg_data`, `ops`, and `indirect_type` fields are initialized here.

## Control Flow
Read and write paths first apply bridge policy checks such as `PPC_INDIRECT_TYPE_NO_PCIE_LINK`, `ppc_md.pci_exclude_device()`, config-type selection for secondary buses, extended-register encoding, and endianness selection. They then program the config address register and access the data window using width-specific reads or writes. `setup_indirect_pci()` ioremaps the containing pages for the address/data windows, stores the translated pointers in the hose, and installs `indirect_pci_ops`.

## Dependencies
Depends on PowerPC PCI host bridge structures, machine-specific `ppc_md.pci_exclude_device()` policy, MMIO mapping, and the PCI core's `pci_ops` contract.

## Integration Points
Board and bridge-specific setup code, such as `grackle.c`, call `setup_indirect_pci()` to attach these generic config-space operations to a `pci_controller`.

## Risks
Behavior is highly flag-driven, so subtle bridge quirks depend on correct `indirect_type` bits. Only one page is mapped per window, which is fine for the expected register layout but assumes address/data windows do not cross page boundaries unexpectedly. There is no explicit unmap/teardown support here.

## Test/Build Signals
The primary signal is successful PCI enumeration and config reads/writes on indirect host bridges. The file has no self-tests; build coverage comes from any platform selecting this helper.
