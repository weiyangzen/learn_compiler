# Research: sources/linux/drivers/gpu/drm/xe/compat-i915-headers/intel_pci_config.h

## Purpose
This header forwards i915 Intel PCI configuration definitions into the Xe display compatibility include set.

## Important APIs/data structures
- It includes `../../i915/intel_pci_config.h`.
- It adds no local declarations.

## Control flow
There is no runtime control flow.

## Dependencies
It depends on the i915 PCI config header and any kernel PCI types included from there.

## Integration points
Shared display code can keep using the i915 include path while building in the Xe driver.

## Risks
Pass-through compatibility headers can hide dependencies on i915 internals. Any incompatible i915 header change will surface in Xe display compilation.

## Test/build signals
The signal is successful Xe display compilation for code paths that need Intel PCI config constants or helpers.
