# Research: sources/linux/include/uapi/linux/pci_regs.h

## Purpose
This header exports standard PCI, PCI-X, PCI Express, HyperTransport, SR-IOV, CXL DVSEC, and related configuration-space register offsets and bit masks. It is a reference ABI for code that decodes or programs PCI configuration space.

## Important APIs/Data Structures
The file defines configuration-space sizes, standard header offsets, command/status bits, BAR masks, bridge and CardBus registers, conventional capability IDs and layouts, MSI/MSI-X registers, PCI-X fields, PCIe capability registers, extended capability IDs, AER, VC, power budgeting, RCEC, vendor/DVSEC, HyperTransport, ARI, ATS, PRI, PASID, SR-IOV, LTR, ACS, SATA, resizable BAR, DPA, TPH, DPC, PTM, L1 substate, DLF, physical-layer, NPEM, DOE, Device 3, IDE, and CXL DVSEC register definitions. Helper macros extract fields from extended capability headers and various capability words.

## Control Flow
There is no executable control flow. Consumers read PCI configuration space, locate standard or extended capabilities, then apply these offsets and masks to interpret or update fields. Many register blocks are relative to a located capability base.

## Dependencies
The header is self-contained in visible includes but uses bit helper macros such as `_BITUL` and `__GENMASK`, expected from the surrounding Linux UAPI include environment. It is often included via `<linux/pci.h>`.

## Integration Points
Integration points include PCI enumeration tools, kernel-adjacent utilities, VFIO management code, diagnostics, firmware tooling, and drivers that need shared UAPI constants. The CXL DVSEC definitions connect PCI config parsing with CXL device discovery.

## Risks
Offsets are context-sensitive: standard header offsets are absolute within config space, while capability offsets are relative to capability bases. Some fields are deprecated compatibility aliases. PCIe capability version affects which registers are safe to access. Several feature blocks have variable-size arrays or stream blocks, so callers must compute offsets from capability counts and validate config-space bounds.

## Test/Build Signals
Build tests include broad inclusion and macro expansion on target architectures. Runtime validation can scan real or emulated PCI devices, verify capability walking with `PCI_EXT_CAP_NEXT`, decode known device registers, and test that variable blocks such as SR-IOV BARs, DOE mailboxes, and CXL DVSECs stay within reported capability lengths.
