# Research: sources/linux/drivers/ipack/ipack.c

## Purpose
This file implements the Linux IndustryPack bus core. It registers the `ipack` bus type, matches IPack devices to IPack drivers by ID PROM data, manages bus and device lifetimes, reads/parses ID spaces, and exports bus/driver/device helper APIs.

## Important APIs/data structures
Important exported APIs include `ipack_bus_register()`, `ipack_bus_unregister()`, `ipack_driver_register()`, `ipack_driver_unregister()`, `ipack_device_init()`, `ipack_device_add()`, `ipack_device_del()`, `ipack_get_device()`, and `ipack_put_device()`. Internal helpers include `ipack_match_one_device()`, `ipack_match_id()`, `ipack_device_read_id()`, CRC helpers, and ID format parsers. The bus exposes sysfs attributes for ID, format, vendor, device, and modalias.

## Control flow
Module init registers the `ipack_bus_type`; exit unregisters it. Carrier drivers register an `ipack_bus_device`, initialize `ipack_device` children, and add them to the bus. Device initialization reads ID PROM bytes from the ID space, checks CRC, parses format 1 or 2 fields, and prepares sysfs/modalias data. Driver registration wraps a Linux `device_driver`; bus matching compares ID table entries and invokes IPack driver probe/remove callbacks.

## Dependencies
The file depends on Linux module, slab, IDA allocation, MMIO accessors, and public IPack definitions from `linux/ipack.h`.

## Integration points
Carrier drivers such as TPCI-200 use the bus registration and child-device APIs. Device drivers such as IPOCTAL use `ipack_driver_register()` and ID tables. Userspace observes devices through sysfs attributes and modalias-based module loading.

## Risks
ID PROM parsing is hardware-facing and CRC-sensitive; bad parsing can prevent driver binding. Device lifetime spans carrier-owned memory spaces and Linux device references, so release ordering must be correct. Bus numbers are allocated with IDA and must be freed on unregister paths.

## Test/build signals
Build requires `CONFIG_IPACK_BUS`. Runtime signals include bus registration, carrier bus number allocation, parsed ID sysfs fields, modalias generation, correct driver matching, and clean unregister paths for all devices on bus removal.
