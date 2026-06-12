# Research: sources/linux/drivers/s390/cio/device.c

## Purpose
Implements the ccw device bus and the I/O subchannel CSS driver. It creates ccw devices for I/O subchannels, performs recognition and registration, handles online/offline sysfs transitions, reacts to subchannel and channel-path events, manages orphaned devices, and registers ccw drivers.

## Important APIs/Data Structures
Defines the `ccw_bus_type`, `io_subchannel_driver`, recovery timer/work, init wait counters, sysfs attributes, and exported ccw APIs. Important functions include `ccw_device_set_online()`, `ccw_device_set_offline()`, `get_ccwdev_by_dev_id()`, `io_subchannel_probe()`, `io_subchannel_sch_event()`, `io_subchannel_chp_event()`, `ccw_device_sched_todo()`, `ccw_driver_register()`, and `ccw_device_siosl()`.

## Control Flow
`io_subchannel_init()` registers the ccw bus and I/O subchannel CSS driver. Probe initializes subchannel fields, allocates or attaches a ccw device, and starts recognition. Recognition completion queues registration work. Online/offline sysfs writes serialize via `private->onoff`, drive the ccw device FSM, call driver callbacks, and hold an online reference. Machine-check subchannel events compute an `io_sch_action`, perform immediate lock-safe state changes, and defer registration/orphan/unregister work to process context when needed.

## Dependencies
Depends on CSS bus/subchannel management, CIO low-level operations, CHSC SIOSL, channel-path masks, the ccw device FSM from other CIO files, blacklist support, CMF, DMA pools, timers, workqueues, and Linux driver core.

## Integration Points
CSS calls this file through `css_driver` callbacks for I/O subchannels. ccw drivers bind through `ccw_driver_register()`. `cmf.c` adds `cmb_enable` behavior to ccw devices. `chsc.c`/`chp.c` path events arrive through `io_subchannel_chp_event()`.

## Risks
This file is concurrency-heavy: device locks, subchannel locks, registration mutexes, workqueue references, timers, and driver-core references must align. Orphan/reprobe paths can move devices between pseudo and real subchannels. Online/offline rollback must preserve references and final FSM states.

## Test/Build Signals
Build requires the rest of s390 CIO plus ccw driver APIs. Runtime signals include ccw bus registration, device recognition/uevents/modaliases, driver probe/remove, sysfs `online`/`availability`/`logging`, recovery after path loss, blacklisted-device purge, and no refcount or lockdep issues during hotplug.
