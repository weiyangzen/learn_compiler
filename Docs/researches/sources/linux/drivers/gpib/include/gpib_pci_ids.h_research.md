# Research: sources/linux/drivers/gpib/include/gpib_pci_ids.h

## Purpose
This header supplies fallback PCI vendor/device IDs used by GPIB PCI board drivers when the kernel PCI headers do not define them.

## Important APIs/data structures
It conditionally defines `PCI_VENDOR_ID_AMCC`, `PCI_VENDOR_ID_CBOARDS`, `PCI_VENDOR_ID_QUANCOM`, and `PCI_DEVICE_ID_QUANCOM_GPIB`.

## Control flow
There is no executable control flow. Preprocessor conditionals avoid redefining IDs already provided by kernel headers.

## Dependencies
It depends only on preprocessor state from included kernel PCI ID headers. It has an include guard.

## Integration points
`ines_gpib.c` includes this header to populate its PCI device ID table and board matching metadata, especially for Quancom and AMCC bridge variants.

## Risks
If upstream kernel IDs change or aliases are added, stale fallback values could cause match drift. This file intentionally does not validate subsystem IDs or BAR layout; consumers must do that in attach logic.

## Test/build signals
Build signal is successful PCI table compilation in board drivers. Runtime signal is matching known Quancom/AMCC-backed GPIB PCI devices with the expected vendor/device IDs.
