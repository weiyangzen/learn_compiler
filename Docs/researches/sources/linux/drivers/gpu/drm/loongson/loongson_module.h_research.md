# Research: sources/linux/drivers/gpu/drm/loongson/loongson_module.h

## Purpose
Declares cross-file module-level globals for the Loongson driver.

## Important APIs/Data Structures
Exposes `extern int loongson_vblank` and `extern struct pci_driver lsdc_pci_driver`.

## Control Flow
No runtime control flow is present.

## Dependencies
Depends on includers seeing the PCI driver type declaration, normally through Linux PCI headers included before or indirectly.

## Integration Points
Included by module entry code and PCI driver code so module init can register the PCI driver and probe code can read the vblank parameter.

## Risks
Global mutable configuration must be read consistently during probe. The header is intentionally small; misuse would be direct dependency expansion.

## Test/Build Signals
Compile-time signal is successful resolution between `loongson_module.c` and `lsdc_drv.c`.
