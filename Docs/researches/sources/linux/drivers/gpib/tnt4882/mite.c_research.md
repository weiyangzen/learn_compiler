# Research: sources/linux/drivers/gpib/tnt4882/mite.c

## Purpose
This file provides a helper layer for National Instruments MITE PCI interface chips used by the TNT4882 GPIB driver. It enumerates NI PCI devices, records them in a module-global list, enables and maps the selected PCI device, configures the MITE window to expose DAQ/GPIB registers, and tears mappings/resources down.

## Important APIs/data structures
- `struct mite_struct *mite_devices` is the global linked list of discovered NI PCI devices.
- `mite_init()` scans PCI devices with vendor ID `PCI_VENDOR_ID_NATINST`, allocates a `mite_struct`, stores a referenced `pci_dev`, and prepends it to the list.
- `mite_setup()` enables the PCI device, sets bus mastering, requests PCI regions, maps BAR0 as MITE registers and BAR1 as DAQ/GPIB registers, writes `MITE_IODWBSR`, and marks the entry used.
- `mite_unsetup()` unmaps BARs, releases PCI regions, disables the PCI device, and clears `used`.
- `mite_cleanup()` drops PCI references and frees all list entries.

## Control flow
The TNT4882 module calls `mite_init()` during module initialization after registering its GPIB interfaces. PCI attach searches `mite_devices` for an unused matching board and calls `mite_setup()` to make MMIO registers available. Detach calls `mite_unsetup()`. Module exit calls `mite_cleanup()`.

## Dependencies
- `mite.h` defines `struct mite_struct`, vendor ID, MITE register offsets, and window-enable bits.
- Linux PCI APIs provide enumeration, references, enable/disable, bus mastering, region request/release, BAR addresses/lengths, and IRQ/device IDs.
- Linux MMIO APIs provide `ioremap()`, `iounmap()`, and `writel()`.

## Integration points
- `tnt4882_gpib.c` consumes `mite_devices`, `mite_setup()`, `mite_unsetup()`, `mite_irq()`, and `mite_device_id()`.
- `daq_io_addr` becomes the TNT4882/NEC7210 register base used by the main driver.
- The composite Makefile links this helper into `tnt4882.o`.

## Risks
- `mite_setup()` does not unwind earlier steps on later failures; failed BAR mapping can leave the device enabled, regions requested, or BAR0 mapped.
- `mite_init()` returns early on allocation failure and leaves already discovered devices in the list without reporting partial discovery.
- The helper scans all NI vendor devices and leaves supported-device filtering to TNT4882 attach.
- `used` is not protected by a local lock; attach paths must be serialized by the surrounding GPIB core.

## Test/build signals
- Built into `tnt4882.o` via `tnt4882-objs := tnt4882_gpib.o mite.o`.
- Runtime signals include `pr_err()` failures for enabling devices, requesting regions, or mapping BARs. Hardware validation should cover multiple NI PCI devices, attach/detach reuse, and error injection for BAR/region failures.
