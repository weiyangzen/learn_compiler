# Research: sources/linux/include/linux/peci-cpu.h

## Purpose
Declares CPU-oriented PECI helpers and constants for Intel package configuration space, temperature, PCI-local, endpoint PCI-local, and MMIO reads.

## Important APIs/Data Structures
VFM macros pack and unpack vendor-family-model identifiers with `VFM_MAKE()`, `VFM_MODEL()`, `VFM_FAMILY()`, and `VFM_VENDOR()`. PECI PCS constants identify package ID, module temperature, thermal margin, DIMM temperature, temperature target, and TDP units. External APIs are `peci_temp_read()`, `peci_pcs_read()`, `peci_pci_local_read()`, `peci_ep_pci_local_read()`, and `peci_mmio_read()`.

## Control Flow
Callers pass a `struct peci_device *` plus command-specific address fields. Implementations outside this header encode a PECI request, submit it through the PECI controller, and decode returned data into the provided output pointer.

## Dependencies
It includes `linux/types.h`, imports Intel family constants from the x86 tree, and forward-declares `struct peci_device`.

## Integration Points
Hardware monitoring, CPU telemetry, and platform management drivers use these helpers on top of the generic PECI device/controller layer in `peci.h`.

## Risks
The header copies x86 VFM layout locally; drift from x86 CPU ID definitions would misclassify devices. Register index/parameter combinations are hardware-specific and must be validated by implementations. Output pointers must be non-null and sized for the documented data width.

## Test/Build Signals
Build coverage should verify VFM macros and Intel-family include availability. Runtime tests need PECI hardware or mocks that exercise temperature, PCS, PCI, endpoint PCI, and MMIO read paths.
