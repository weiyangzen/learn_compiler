# Research: sources/linux/drivers/md/dm-vdo/thread-device.c

## Purpose
`thread-device.c` provides a small global registry that associates the current thread with a VDO device id. It is a typed wrapper around the generic thread registry.

## Important APIs/Data Structures
The file owns one static `struct thread_registry device_id_thread_registry`. Its public functions are `vdo_register_thread_device_id()`, `vdo_unregister_thread_device_id()`, `vdo_get_thread_device_id()`, and `vdo_initialize_thread_device_registry()`.

## Control Flow
Initialization delegates to `vdo_initialize_thread_registry()`. Registration stores the current thread with a caller-provided `unsigned int *` id pointer. Lookup retrieves the pointer for the current thread and returns its value, or `-1` when the current thread is not registered. Unregistration removes the current thread from the registry.

## Dependencies
It includes `thread-device.h`, which includes `thread-registry.h`. All concurrency behavior is provided by the generic registry implementation.

## Integration Points
VDO worker threads can register their device id so logging, diagnostics, or shared utility code can determine which device context the current thread belongs to without passing the id through every call.

## Risks
The registry stores a pointer, not a copied id, so the pointed-to `unsigned int` must outlive the registration. Every registered thread must unregister before its `registered_thread` object or id pointer disappears. Unregistered lookups return `-1`, so callers need to treat negative values as "unknown".

## Test/Build Signals
Tests should initialize the registry, register a stack or embedded `registered_thread`, confirm lookup returns the id, unregister, and confirm lookup returns `-1`. Race-sensitive validation belongs in `thread-registry.c` tests.
