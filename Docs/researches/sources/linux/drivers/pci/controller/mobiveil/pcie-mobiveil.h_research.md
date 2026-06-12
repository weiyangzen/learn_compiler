# Research: sources/linux/drivers/pci/controller/mobiveil/pcie-mobiveil.h

## Purpose
This header defines the shared Mobiveil PCIe register layout, bit fields, constants, state structures, operation hooks, helper prototypes, and inline CSR accessors used by the Mobiveil core, host layer, and platform wrappers.

## Important APIs and Data Structures
Important structures include `struct mobiveil_msi`, `struct mobiveil_rp_ops`, `struct mobiveil_root_port`, `struct mobiveil_pab_ops`, and `struct mobiveil_pcie`. Important constants describe PAB control/status registers, AMBA/PEX mapping windows, interrupt bits, MSI registers, window types, MSI vector count, and link polling timings. The header declares `mobiveil_pcie_host_probe()`, `mobiveil_host_init()`, `program_ob_windows()`, `program_ib_windows()`, and CSR access helpers.

## Control Flow
The header has no runtime control flow. Its inline wrappers call `mobiveil_csr_read()` or `mobiveil_csr_write()` with fixed access sizes for byte, word, and dword CSR operations.

## Dependencies
It includes Linux PCI, IRQ, and MSI headers plus the local shared `../../pci.h`. It assumes consumers use Linux irqdomain/MSI conventions and Mobiveil hardware with PAB paged registers and APIO/PPIO translation windows.

## Integration Points
All Mobiveil source files in this group include this header. It is the contract between the platform wrappers, the shared host layer, and the low-level CSR/window helpers. Platform-specific drivers fill `mobiveil_pab_ops` or `mobiveil_rp_ops` to override default behavior.

## Risks
Because the header encodes register offsets and structure layouts shared across multiple objects, changes can break both generic and Layerscape drivers. Window and MSI constants such as `MAX_PIO_WINDOWS` and `PCI_NUM_MSI` limit supported hardware exposure unless updated consistently.

## Test and Build Signals
Build signals include all Mobiveil objects compiling against the same declarations and no unresolved helper symbols. Runtime validation is indirect: correct interrupt routing, MSI allocation, window programming, and link detection depend on these definitions matching hardware.
