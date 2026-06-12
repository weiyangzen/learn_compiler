# Research: sources/linux/drivers/siox/siox-core.c

## Purpose
Implements the SIOX bus core: master allocation/registration, device add/remove via sysfs, polling thread, status/watchdog validation, driver matching/probing, sysfs attributes, and exported helper APIs.

## Important APIs/Data Structures
Key exported APIs are `siox_device_synced`, `siox_device_connected`, `siox_master_alloc`, `devm_siox_master_alloc`, `siox_master_register`, `siox_master_unregister`, `devm_siox_master_register`, and `__siox_driver_register`. Internal state revolves around `struct siox_master`, `struct siox_device`, `siox_bus_type`, and sysfs attributes for masters and devices.

## Control Flow
Core init registers the `siox` bus. A master driver allocates a master, supplies `pushpull`, and registers it; registration starts a polling kthread and adds the master device. Users add supported devices through `device_add`, which grows the shared buffer, registers a SIOX device, and tracks sysfs kernfs nodes. The poll thread periodically builds outbound status/data bytes from devices in reverse input order, calls the master's `pushpull`, validates returned status counter/type/watchdog bits, updates error counters and connected state, notifies sysfs, and delivers data to bound drivers only when connected. Stop/unregister clears connected state and unregisters child devices.

## Dependencies
Depends on Linux bus/device model, kthreads, mutexes, sysfs/kernfs notifications, tracepoints, module ownership, devres, jiffies, and the public SIOX headers.

## Integration Points
GPIO and other master drivers use the exported master APIs. SIOX function drivers register through `__siox_driver_register` and provide probe plus set/get data callbacks. Userspace controls masters and creates/removes devices through sysfs attributes.

## Risks
Device creation currently accepts only `siox-12x8` with fixed byte counts. Polling and sysfs operations share a master mutex; unregister carefully drops it before `device_unregister`. Buffer resizing never shrinks. Watchdog is intentionally withheld when a device or previous device is unsynced. Core registration timing can return `-EPROBE_DEFER` to early master/driver registration.

## Test/Build Signals
Build with `CONFIG_SIOX`. Runtime tests should cover bus registration, master probe/defer, active start/stop, sysfs device_add/remove, polling status transitions, watchdog/status error counters, driver probe/remove/shutdown, tracepoint emission, and master unregister while devices exist.
