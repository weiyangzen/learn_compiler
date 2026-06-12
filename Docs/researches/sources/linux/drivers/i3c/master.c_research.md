# Research: sources/linux/drivers/i3c/master.c

## Purpose
This file implements the I3C core bus and master-controller framework: bus registration, device enumeration, CCC helpers, dynamic address management, I2C compatibility, IBI dispatch, DMA mapping helpers, and master registration/unregistration.

## Important APIs/Data Structures
- Global `i3c_bus_idr`, `i3c_core_lock`, and `i3c_bus_notifier` track registered I3C buses.
- `i3c_bus_type` defines matching, probing, and removal for I3C devices.
- Address-slot helpers maintain reserved, I2C, I3C, and desired-address states.
- CCC helpers build and send common-command-code transactions for RSTDAA, ENTDAA, ENEC/DISEC, DEFSLVS, SETDA, GETPID/BCR/DCR/MRL/MWL/MXDS/HDRCAP.
- `i3c_master_register()` and `i3c_master_unregister()` are the controller-driver entry points.
- Generic IBI pool APIs allocate, queue, recycle, and free `struct i3c_ibi_slot` objects.

## Control Flow
Initialization registers an I2C bus notifier and the I3C bus type. Master registration validates controller ops, initializes the bus ID and address slots, parses OF child boardinfo, computes pure/mixed bus mode, allocates a workqueue, runs `i3c_master_bus_init()`, adds the master device, exposes an I2C adapter, notifies bus addition, and registers discovered I3C devices. Bus init attaches static I2C devices, calls controller `bus_init()`, resets dynamic addresses, disables events, reserves requested dynamic addresses, optionally applies SETDASA for static-address devices, and runs DAA. DAA calls controller `do_daa()` under the maintenance lock, then registers new devices. I2C adapter transfers find the matching `i2c_dev_desc` and delegate to controller `i2c_xfers()`. IBI hardware events are queued to per-device workqueues and delivered to client handlers.

## Dependencies
- I3C public headers and internal helpers.
- I2C core for compatibility adapter and device notifier.
- OF parsing for bus children, `reg`, `assigned-address`, and bus speed properties.
- Runtime PM, DMA mapping, workqueues, notifier chains, IDR, rwsem, and driver core APIs.

## Integration Points
- Hardware master drivers provide `struct i3c_master_controller_ops`.
- I3C client drivers register on `i3c_bus_type` through `device.c`.
- I2C devices on a mixed I3C bus appear through the embedded I2C adapter.
- Sysfs exposes bus/device attributes such as mode, current master, SCL frequencies, PID/BCR/DCR, dynamic address, HDR capability, hotjoin, DAA trigger, and optional NACK retry count.

## Risks
- Locking is central: maintenance uses the bus rwsem in write mode, normal operations use read mode, and controller drivers must still serialize their hardware queues.
- Dynamic-address reservation has many corner cases around firmware-requested addresses, duplicate PIDs, hotjoin, and address restoration after DAA.
- IBI enable/disable interacts with runtime PM and pending workqueue completion.
- Error handling during master registration must unwind devices, adapters, workqueues, PM, and bus IDs in the right order.
- Secondary masters are explicitly not supported.

## Test/Build Signals
- Build `CONFIG_I3C` with multiple controller drivers.
- Test pure and mixed bus modes, OF-described I2C/I3C children, DAA and hotjoin DAA, I2C compatibility transfers, sysfs attributes, runtime PM, DMA mapping with bounce buffers, and IBI lifecycle.
- Lockdep, KASAN, and fault-injection coverage are useful for registration and DAA unwind paths.
