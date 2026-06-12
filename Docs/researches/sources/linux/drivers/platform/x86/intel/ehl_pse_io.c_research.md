# Research: sources/linux/drivers/platform/x86/intel/ehl_pse_io.c

## Purpose
This PCI driver enumerates Intel Elkhart Lake Programmable Service Engine I/O blocks and creates auxiliary child devices for GPIO and Timed I/O functions.

## Important APIs/Data Structures
`ehl_pse_io_dev_create()` builds an `ehl_pse_io_data` payload containing a 4 KiB MMIO resource slice and one MSI vector. It uses `__devm_auxiliary_device_create()` with names from `linux/ehl_pse_io_aux.h`.

## Control Flow
PCI probe enables the device with managed PCI helpers, sets bus master, allocates exactly two MSI vectors, then creates child auxiliary devices for GPIO at BAR0 offset 0 and TIO at BAR0 offset 4 KiB. Device ID combines PCI domain and `pci_dev_id()`.

## Dependencies
The driver depends on PCI, MSI vectors, auxiliary bus support, BAR0 resources, and the shared EHL PSE I/O auxiliary header defining data and child names.

## Integration Points
It binds PCI IDs `0x4b88` and `0x4b89` and delegates actual GPIO/TIO functionality to auxiliary drivers. The resource split and vector index are the ABI to those child drivers.

## Risks
The code assumes BAR0 contains two contiguous 4 KiB function windows and that two MSI vectors are always available. It has no remove callback because devm and PCI managed resources own cleanup.

## Test/Build Signals
Build requires `CONFIG_INTEL_EHL_PSE_IO`, PCI, and AUXILIARY_BUS. Runtime signals are successful PCI probe, allocation of two MSI vectors, and registration of both auxiliary children with expected MMIO/IRQ resources.
