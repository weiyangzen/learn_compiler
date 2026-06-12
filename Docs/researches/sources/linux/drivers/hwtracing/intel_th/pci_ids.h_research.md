# Research: sources/linux/drivers/hwtracing/intel_th/pci_ids.h

## Purpose
`pci_ids.h` defines Intel Trace Hub/NPK PCI device ID constants used by the PCI transport driver.

## Important APIs/data structures
The file contains only `#define PCI_DEVICE_ID_INTEL_NPK_*` constants for many Intel platforms, including Comet Lake, Granite Rapids, Broxton, Denverton, Gemini Lake, Sapphire Rapids, Ice Lake, Tiger Lake, Alder Lake, Raptor Lake, Meteor Lake, Lunar Lake, Nova Lake, and Panther Lake variants.

## Control flow
There is no runtime control flow. The constants are consumed at compile time by `pci.c` in `intel_th_pci_id_table[]`.

## Dependencies
It depends on PCI device ID naming conventions and Linux PCI matching macros in the including file. The values must match hardware vendor/device IDs.

## Integration points
`pci.c` includes this header and associates each ID with `struct intel_th_drvdata` quirks or `NULL` defaults. The resulting table is exported through `MODULE_DEVICE_TABLE(pci, ...)` for module autoload.

## Risks
An incorrect ID can bind the driver to unsupported hardware or fail to bind supported hardware. Missing capability association can disable required workarounds, such as TSCU enablement, MINTCTL support, or broken multiblock handling.

## Test/build signals
Compilation of `pci.c` validates all constants. Runtime/module-alias testing should confirm devices with these IDs autoload `intel_th_pci` and receive the expected capability data.
