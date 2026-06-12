# Research: sources/linux/drivers/pci/endpoint/functions/Kconfig

## Purpose
This Kconfig file defines selectable PCI endpoint function drivers: test, NTB, virtual NTB, and MHI endpoint functions.

## Important APIs/data structures
- `PCI_EPF_TEST` enables the endpoint test function and selects `CONFIGFS_FS` and `CRC32`.
- `PCI_EPF_NTB` enables the multi-endpoint Non-Transparent Bridge function and selects `CONFIGFS_FS`.
- `PCI_EPF_VNTB` enables a virtual NTB function between root port and endpoint; it depends on `NTB`.
- `PCI_EPF_MHI` enables the endpoint function for the MHI bus and depends on `MHI_BUS_EP`.

## Control flow
There is no runtime control flow. The file gates which endpoint function driver objects the functions Makefile can build.

## Dependencies
- Every symbol depends on `PCI_ENDPOINT`.
- NTB and test functions require configfs for provisioning.
- Virtual NTB additionally depends on the NTB subsystem.
- MHI depends on endpoint-side MHI bus support.

## Integration points
- The selected symbols map directly to object names in `drivers/pci/endpoint/functions/Makefile`.
- Function drivers register with the PCI EPF core and are typically created or configured through endpoint configfs.
- `PCI_EPF_MHI` ties PCI endpoint support to the MHI endpoint controller stack.

## Risks
- Selecting an endpoint function without a compatible endpoint controller still builds but may not bind usefully at runtime.
- NTB-like options have different topology assumptions; selecting the wrong one for hardware leads to configuration failure.
- MHI requires platform resources beyond PCI endpoint core, including MHI endpoint support and usually MMIO/doorbell resources.

## Test/build signals
- Build matrix should include each tristate as built-in and module where supported.
- Kconfig dependency tests should verify MHI is hidden without `MHI_BUS_EP` and virtual NTB is hidden without `NTB`.
