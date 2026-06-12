# Research: sources/linux/include/linux/i3c/master.h

## Purpose
This header defines the kernel-side I3C master-controller framework contract. It describes I3C/I2C devices on a shared I3C bus, bus state, dynamic address handling, in-band interrupt (IBI) support, DMA mapping helpers, notifier hooks, and the operation table that concrete I3C master drivers must implement.

## Important APIs/Data Structures
Key structures are `struct i3c_master_controller`, `struct i3c_master_controller_ops`, `struct i3c_bus`, `struct i3c_dev_desc`, `struct i2c_dev_desc`, `struct i3c_device`, `struct i3c_device_ibi_info`, `struct i3c_ibi_slot`, and `struct i3c_dma`. Address ownership is represented with `enum i3c_addr_slot_status` in a packed address-slot bitmap. Bus modes use `enum i3c_bus_mode`, and open-drain speed adjustment uses `enum i3c_open_drain_speed`. Public framework entry points include `i3c_master_register()`, `i3c_master_unregister()`, `i3c_master_do_daa()`, `i3c_master_add_i3c_dev_locked()`, `i3c_master_do_i2c_xfers()`, CCC helpers such as `i3c_master_enec_locked()`, generic IBI pool helpers, hotjoin helpers, bus notifiers, and inline accessors for controller-private per-device data.

## Control Flow
The expected lifecycle is registration of an initialized `struct i3c_master_controller` with `i3c_master_register()`, bus initialization through `ops->bus_init`, master information publication with `i3c_master_set_info()`, discovery/address assignment through DAA, and attachment of discovered I3C/I2C devices via controller callbacks. Transfers flow through `ops->i3c_xfers` and `ops->i2c_xfers`. IBI handling is split: device drivers request IBI support, the controller allocates/recycles slots, hardware queues incoming IBI payloads through `i3c_master_queue_ibi()`, and handlers run from a workqueue.

## Dependencies
The header depends on core kernel device, list, locking, workqueue, DMA, I2C, I3C CCC, and I3C device definitions. It imports `asm/bitsperlong.h`, `linux/bitops.h`, `linux/i2c.h`, `linux/i3c/ccc.h`, `linux/i3c/device.h`, `linux/rwsem.h`, `linux/spinlock.h`, and `linux/workqueue.h`. Its declarations assume implementations in the I3C core and concrete master drivers.

## Integration Points
I3C master drivers implement `struct i3c_master_controller_ops`; I3C device drivers see `struct i3c_device`; legacy I2C devices integrate through the embedded `struct i2c_adapter`. Device tree or firmware data enters via `struct i3c_dev_boardinfo` and `struct i2c_dev_boardinfo`. Runtime PM, hotjoin, bus-wide notifiers, DMA mappings, and IBI workqueues are framework integration points.

## Risks
Most APIs assume callers respect bus locking, especially functions with `_locked` suffix and helpers that manipulate dynamic addresses. Mis-sized IBI payloads, failing to recycle IBI slots, or enabling IBIs before `request_ibi` setup can leak resources or stall interrupts. Mixed I2C/I3C buses require correct timing and LVR handling; assigning reserved or already-used addresses can break enumeration. Optional callbacks need careful NULL handling by framework code and drivers.

## Test/Build Signals
Build coverage comes from I3C core and master drivers compiling against this contract. Useful signals are successful compilation of drivers implementing all mandatory ops, I2C compatibility tests through the embedded adapter, DAA and hotjoin enumeration tests, IBI request/enable/disable tests, and DMA-map/unmap cleanup tests. Lockdep and runtime PM tests are relevant because bus locking and suspended IBI/hotjoin behavior are explicitly modeled.
