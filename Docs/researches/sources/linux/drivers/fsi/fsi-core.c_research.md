# Research: sources/linux/drivers/fsi/fsi-core.c

## Purpose
This file implements the Linux FSI bus core. It registers the FSI bus and master class, scans master links for CFAM slaves, creates FSI engine devices, exposes CFAM character devices, and provides exported APIs for FSI clients and masters.

## Important APIs/Data Structures
Key exported APIs include `fsi_device_read()`, `fsi_device_write()`, `fsi_slave_read()`, `fsi_slave_write()`, `fsi_get_new_minor()`, `fsi_free_minor()`, `fsi_master_register()`, `fsi_master_unregister()`, `fsi_master_rescan()`, `fsi_driver_register()`, and `fsi_driver_unregister()`. The file uses `struct fsi_master`, `struct fsi_slave`, `struct fsi_device`, `fsi_bus_type`, `fsi_master_class`, IDAs for master/minor allocation, and CFAM `cdev` handling.

## Control Flow
`fsi_init()` allocates a char-device range, registers the FSI bus, and registers the master class. A master driver calls `fsi_master_register()`, which assigns an index, registers the master device, and scans links unless `no-scan-on-init` is present. Scanning enables each link, sends a break, initializes slave 0, sets SMODE/SLBUS, creates a CFAM char device, exposes raw/sysfs attributes, and scans engine config entries into `fsi_device`s. Client drivers bind via `fsi_bus_match()`. Rescan unscans then scans under `scan_lock`.

## Dependencies
The core depends on CRC4 for CFAM/config validation, device model/bus APIs, OF matching, char-device APIs, uaccess, IDA allocation, trace events, and the master ABI in `fsi-master.h`.

## Integration Points
All listed FSI master drivers register through this core. SBEFIFO, hub master, and other FSI clients bind to devices created by `fsi_slave_scan()`. The exported `fsi_cdev_type` and minor allocation are used by client char devices.

## Risks
Enumeration currently supports only slave ID 0 per link. Error handling may reset links via TERM/BREAK and retry, which can affect in-flight users. Minor numbering has legacy and new-node modes that affect userspace. Range claiming is only minimally checked and does not detect overlap.

## Test/Build Signals
Build signals include exported symbols resolving for master/client modules. Runtime signals include bus/class registration, master device creation, CFAM CRC success, engine config CRC success, `/dev/cfam*` or `/dev/fsi/cfam*` nodes, sysfs attributes, and successful client driver probes.
