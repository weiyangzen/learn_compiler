# Research: sources/linux/drivers/firmware/edd.c

## Purpose
This file exports BIOS Enhanced Disk Drive data collected during early x86 boot through `/sys/firmware/edd`. It translates setup-time `edd` records into per-INT13 disk kobjects with readable attributes for MBR signatures, EDD extension flags, geometry, host bus, interface path, and raw parameter data.

## Important APIs/Data Structures
Core structures are `struct edd_device`, which binds a device index, optional MBR signature, `struct edd_info`, and kobject, and `struct edd_attribute`, which combines sysfs metadata with show/test callbacks. The file defines many `EDD_DEVICE_ATTR()` entries and stores registered devices in `edd_devices[]`. Important helpers include `edd_dev_set_info()`, `edd_has_edd30()`, `edd_get_pci_dev()`, and `edd_num_devices()`.

## Control Flow
`late_initcall(edd_init)` checks whether BIOS supplied any MBR signatures or EDD info. It creates a firmware kset named `edd`, allocates an `edd_device` for each detected device, initializes the kobject as `int13_devXX`, and conditionally creates attributes whose test callbacks pass. PCI-style EDD paths also get a `pci_dev` symlink. `edd_exit()` unregisters devices and the kset.

## Dependencies
The driver depends on `linux/edd.h` setup data, sysfs/kobject support, PCI lookup helpers, block/firmware headers, and kernel module infrastructure. It assumes firmware setup code has already populated the global `edd` structure.

## Integration Points
Userspace inventory tools consume `/sys/firmware/edd/int13_dev*`. The optional `pci_dev` symlink connects BIOS disk metadata to the Linux PCI device model. The module can be built in and has an exit path for modular configurations.

## Risks
EDD data comes from BIOS calls and can be partial or inconsistent, so attributes are gated by validity tests. Host bus and interface decoding relies on fixed-width printable strings. Raw-data size is clamped to the parameter structure. This source snapshot contains visible duplicated lines around one `return -EINVAL` and one attribute declaration, which are notable build-risk signals.

## Test/Build Signals
Build signals include `CONFIG_EDD`-style firmware support and successful module compilation. Runtime signals are the boot message `BIOS EDD facility ... devices found`, populated `/sys/firmware/edd`, and correct presence/absence of conditional files for old versus EDD 3.0 records. PCI symlink behavior should be checked on PCI/XPRS paths.
