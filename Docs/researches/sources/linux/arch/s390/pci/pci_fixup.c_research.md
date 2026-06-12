# Research: sources/linux/arch/s390/pci/pci_fixup.c

## Purpose
Registers a small architecture-specific PCI fixup for IBM ISM devices whose BAR semantics differ
from ordinary mappable MMIO resources.

## Important APIs/Data Structures
The only substantive API is `zpci_ism_bar_no_mmap()`, which sets `pdev->non_mappable_bars = 1`, plus
the `DECLARE_PCI_FIXUP_EARLY()` registration tying that helper to `PCI_VENDOR_ID_IBM` and
`PCI_DEVICE_ID_IBM_ISM`.

## Control Flow
Control flow is entirely PCI-core driven: when a matching device appears during early fixup
processing, the callback marks the BAR set as non-mappable and returns. There is no local discovery,
probing, or teardown logic.

## Dependencies
Depends on the generic PCI fixup mechanism and vendor/device IDs from the PCI headers. The code
assumes later layers respect `non_mappable_bars` when exposing or validating mappings.

## Integration Points
Integration is narrow but important: it prevents higher layers and userspace from treating an ISM
BAR like normal MMIO. That aligns the generic PCI view with device-specific expectations already
understood by dedicated ISM drivers.

## Risks
The risk is under-modeling the exception: the fixup is binary and vendor/device specific, so any
future ISM-like quirk with different behavior would need another targeted rule. If the flag were
omitted, downstream code could attempt invalid `mmap()` or access patterns.

## Test/Build Signals
Build and runtime signals are the early PCI fixup declaration and the absence of any other code
paths. Validation is observational: matching devices should expose non-mappable BAR state during
enumeration.
