# Research: sources/linux/include/linux/raspberrypi/vchiq_arm.h

## Purpose
This header defines ARM-side VCHIQ driver management, per-instance state, user-service queues, bulk waiter tracking, and platform registration hooks for the Raspberry Pi VCHIQ driver.

## Important APIs/data structures
Constants size completions, services, elements, message queues, and deferred callbacks. `enum USE_TYPE_E` distinguishes service and whole-VCHIQ use counts. `struct vchiq_platform_info` records cache-line size. `struct vchiq_drv_mgmt` stores firmware handle, platform info, connection state, deferred callbacks, fragment allocator state, registers, and embedded `vchiq_state`. `struct user_service`, `bulk_waiter_node`, and `vchiq_instance` hold per-open file/client state. APIs expose service use/release/check, internal use accounting, debugfs accessors, instance metadata, connected callbacks, optional cdev registration, `service_callback()`, and `free_bulk_waiter()`.

## Control flow
Platform setup creates driver management state and embedded core state. User or kernel instances enqueue completions and messages. Service use/release updates counts and may trigger remote use notifications. Optional character-device support registers user-facing control paths.

## Dependencies
It includes mutexes, platform devices, semaphores, atomics, `vchiq_core.h`, and `vchiq_debugfs.h`. Character-device functions depend on `CONFIG_VCHIQ_CDEV`.

## Integration points
This is the bridge between generic VCHIQ core state, Raspberry Pi firmware/platform plumbing, debugfs, and optional userspace character-device access.

## Risks
Several queues are fixed size; overflow handling is critical for completions and messages. Connected state and deferred callbacks are protected by `connected_mutex`; misuse risks callback ordering races. Fragment allocator fields require semaphore discipline.

## Test/build signals
Build with and without `CONFIG_VCHIQ_CDEV`. Runtime signals include VCHIQ connection, cdev registration, service callbacks, completion queue behavior, bulk waiter cleanup, debugfs instance visibility, and suspend/resume or firmware reconnect paths.
