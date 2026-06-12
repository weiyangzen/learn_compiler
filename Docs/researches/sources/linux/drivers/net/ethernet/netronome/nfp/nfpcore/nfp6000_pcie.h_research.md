# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp6000_pcie.h

## Purpose
This header exposes the NFP6000 PCIe CPP constructor to the rest of the driver. It keeps the PCIe implementation private while allowing probe code to instantiate a generic `struct nfp_cpp`.

## Important APIs/Data Structures
The sole public API is `nfp_cpp_from_nfp6000_pcie(struct pci_dev *pdev, const struct nfp_dev_info *dev_info)`. It returns a CPP handle or an error pointer. It references `struct pci_dev`, `struct nfp_cpp`, and `struct nfp_dev_info`.

## Control Flow
There is no executable flow in the header. Consumers include it during PCI probe, pass the discovered PCI device and ASIC metadata, then receive a CPP object backed by the implementation in `nfp6000_pcie.c`.

## Dependencies
It includes `nfp_cpp.h` for the CPP type declaration and relies on `nfp_dev.h` being visible where the function is called or compiled. The implementation also depends on Linux PCI definitions.

## Integration Points
This is the boundary between PCI device setup and generic nfpcore services. Once the constructor succeeds, upper layers use the opaque `struct nfp_cpp` through `nfp_cpp.h` APIs rather than PCIe-specific helpers.

## Risks
Because the header only declares the constructor, the main risk is signature drift between the header and implementation or missing forward declarations in consumers. The declaration also exposes `struct nfp_dev_info`, so include ordering must be correct.

## Test/Build Signals
Compile failures around unknown `struct pci_dev` or `struct nfp_dev_info` indicate include-order issues. Link failures for `nfp_cpp_from_nfp6000_pcie` indicate the PCIe implementation object was not built into the NFP driver.
