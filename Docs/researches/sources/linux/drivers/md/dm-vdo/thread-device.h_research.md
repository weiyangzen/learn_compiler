# Research: sources/linux/drivers/md/dm-vdo/thread-device.h

## Purpose
`thread-device.h` declares the device-id-specific thread registry API used by VDO code to associate the current thread with a device number.

## Important APIs/Data Structures
It exposes `vdo_register_thread_device_id(struct registered_thread *new_thread, unsigned int *id_ptr)`, `vdo_unregister_thread_device_id()`, `vdo_get_thread_device_id()`, and `vdo_initialize_thread_device_registry()`. It reuses `struct registered_thread` from `thread-registry.h`.

## Control Flow
The header has no executable flow. The intended lifecycle is initialize registry, register the current thread with an id pointer, query from the same thread as needed, then unregister before the thread exits.

## Dependencies
It includes `thread-registry.h` for the generic registry types and operations.

## Integration Points
Thread creation or VDO device setup code can use this wrapper instead of directly naming a generic registry. Consumers that only need the current device id call `vdo_get_thread_device_id()`.

## Risks
Callers must manage registration lifetime and id-pointer lifetime. Because the getter returns `int`, valid device ids should not rely on negative values.

## Test/Build Signals
Build coverage should ensure the registration declaration matches the `.c` implementation. Tests should exercise register/get/unregister lifecycle and unregistered lookup behavior.
