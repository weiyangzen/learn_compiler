# Research: sources/linux/sound/pci/asihpi/hpipcida.h

## Purpose

`hpipcida.h` is an include-only initializer for the AudioScience HPI PCI device table. It maps supported PCI vendor/device/subsystem combinations to the hardware-specific HPI entry point function encoded in `driver_data`.

## Important APIs and Data Structures

The file contributes `struct pci_device_id` initializer rows for TI DSP6205 and PCI2040 devices with AudioScience subsystem vendor matching. The driver data values are `(kernel_ulong_t)HPI_6205` and `(kernel_ulong_t)HPI_6000`. A final zero row terminates the table.

## Control Flow

There is no standalone control flow. When included inside `asihpi_pci_tbl[]`, `hpimsgx.c` iterates these entries in `hpi_lookup_entry_point_function()` and returns the matching handler function pointer for a probed PCI device.

## Dependencies

The header depends on PCI ID constants, `PCI_ANY_ID`, `kernel_ulong_t`, and HPI hardware handler symbols being visible from the including C file and its included HPI internals.

## Integration Points

It integrates ASI PCI probe data with the message router. `hpioctl.c` builds a `struct hpi_pci` resource and sends create-adapter; `hpimsgx.c` uses this table to choose the correct hardware module for that PCI device.

## Risks

The file is not a complete guarded header; it must be included only in an array initializer context. Adding entries in the wrong grouping can change handler selection order. Casting function pointers through `kernel_ulong_t` requires consistent reconstruction by the lookup code.

## Test and Build Signals

Build signals include successful compilation of the containing PCI table and valid references to `HPI_6000` and `HPI_6205`. Runtime signals include supported ASI PCI devices matching the intended handler and unsupported devices reaching the zero terminator without a bogus entry point.
