# Research: sources/linux/drivers/media/pci/mgb4/mgb4_sysfs.h

## Purpose
`mgb4_sysfs.h` publishes sysfs attribute arrays for MGB4 PCI, input, and output devices.

## Important APIs/Data Structures
It declares `mgb4_pci_attrs`, `mgb4_fpdl3_in_attrs`, `mgb4_gmsl3_in_attrs`, `mgb4_gmsl1_in_attrs`, `mgb4_fpdl3_out_attrs`, `mgb4_gmsl3_out_attrs`, and `mgb4_gmsl1_out_attrs`.

## Control Flow
Core adds PCI attribute groups during probe. VIN/VOUT creation selects the correct per-module attribute array based on module type and attaches it to video devices.

## Dependencies
It depends on Linux device attribute arrays and implementations in the sysfs `.c` files.

## Integration Points
This header connects `mgb4_core.c`, `mgb4_vin.c`, and `mgb4_vout.c` to attribute definitions split by PCI, input, output, and module type.

## Risks
An attribute array must match the capabilities of the selected module; exposing unsupported controls can cause invalid I2C or register writes.

## Test/Build Signals
Runtime signals are expected sysfs files appearing under PCI/video devices for FPDL3/GMSL variants and clean removal of groups.
