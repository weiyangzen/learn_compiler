# Research: sources/linux/include/linux/pci-tph.h

## Purpose
Declares PCIe TLP Processing Hints helpers and memory-type distinction for steering tag queries.

## Important APIs/Data Structures
`enum tph_mem_type` distinguishes volatile memory and persistent memory steering-tag contexts. With `CONFIG_PCIE_TPH`, APIs set steering table entries, get CPU steering tags for a memory type, enable/disable TPH, and query steering table size/location.

## Control Flow
Enabled builds call PCIe TPH implementations to configure device steering behavior. Disabled builds return `-EINVAL` for setters/getters/enablers and make disable a no-op; table size/location helpers are declared only in the enabled branch.

## Dependencies
References `struct pci_dev` and integer types from PCI/kernel headers included by users.

## Integration Points
PCIe device drivers and platform policy code use these helpers to configure TPH steering tags based on CPU and volatile versus persistent memory targets.

## Risks
Incorrect steering tags can degrade performance or route hints poorly. Callers must handle unsupported `-EINVAL` returns and avoid using enabled-only table query functions without the feature.

## Test/Build Signals
Build coverage should include `CONFIG_PCIE_TPH` on and off. Runtime signals include successful TPH capability enablement, steering table programming, and CPU tag lookup for both memory types.
