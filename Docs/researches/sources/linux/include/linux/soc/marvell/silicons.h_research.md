# Research: sources/linux/include/linux/soc/marvell/silicons.h

## Purpose
Provides a Marvell silicon-family predicate for PCI devices, currently focused on CN20K detection.

## Important APIs/Data Structures
`CN20K_CHIPID` is `0x20`. On ARM64, `is_cn20k(struct pci_dev *pdev)` checks the low byte of `pdev->subsystem_device`; on other builds it returns false while consuming the argument.

## Control Flow
Drivers call `is_cn20k()` during probe or quirk selection to choose CN20K-specific behavior.

## Dependencies
Depends on PCI device structures and ARM64 build selection.

## Integration Points
Marvell PCI drivers can share subsystem-device parsing through this helper.

## Risks
The helper assumes a specific subsystem-device encoding. Devices with different encoding could be misclassified. Non-ARM64 fallback suppresses CN20K behavior.

## Test/Build Signals
Build signals are PCI users compiling on ARM64 and compile-test platforms. Runtime signals include CN20K quirks activating only for matching subsystem IDs.
