# Research: sources/linux/drivers/gpu/drm/i915/i915_pci.h

## Purpose
This header declares i915 PCI driver registration and resource-validation helpers.

## Important APIs and Data Structures
It forward-declares `struct pci_dev` and declares `i915_pci_register_driver()`, `i915_pci_unregister_driver()`, and `i915_pci_resource_valid(struct pci_dev *pdev, int bar)`.

## Control Flow
There is no runtime logic in the header. The implementation in `i915_pci.c` performs PCI core registration and BAR checks.

## Dependencies
The header depends on Linux types and PCI declarations supplied by including code.

## Integration Points
`i915_module.c` calls register/unregister during module load/unload. Other code can use `i915_pci_resource_valid()` to validate PCI BAR resources consistently with probe.

## Risks
The registration functions should only be called from the module-level lifecycle. Calling unregister without successful registration would violate PCI core expectations.

## Test/Build Signals
Successful module build and linking against `i915_pci.c` are the key signals. Runtime coverage belongs to PCI probe/remove tests.
