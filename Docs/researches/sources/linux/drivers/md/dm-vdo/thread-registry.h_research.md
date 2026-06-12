# Research: sources/linux/drivers/md/dm-vdo/thread-registry.h

## Purpose
`thread-registry.h` declares a lightweight registry for associating the current kernel thread with caller-provided context.

## Important APIs/Data Structures
`struct thread_registry` contains a list head and spinlock. `struct registered_thread` contains list links, a `const void *pointer`, and a `struct task_struct *task`. The API consists of initialization, register current thread, unregister current thread, and lookup current thread.

## Control Flow
There is no executable flow in the header. The expected lifecycle is to initialize a registry, register an initialized `registered_thread` object from the thread it describes, perform current-thread lookups, and unregister from that same thread before storage is reclaimed.

## Dependencies
The header includes Linux list and spinlock definitions. `struct task_struct` is referenced by pointer and is resolved through kernel headers included by users or the `.c` file.

## Integration Points
This generic interface is used by `thread-device.c` and can support other per-thread VDO context registries. It is intentionally small so wrappers can provide typed getter/setter behavior.

## Risks
The registry is not a memory owner. Caller-managed node and context lifetimes are critical, especially because the implementation uses RCU readers. Register/unregister must match the current task semantics expected by the implementation.

## Test/Build Signals
Compile checks should validate that all users include appropriate kernel task/list headers. Runtime tests should use RCU debug builds to catch premature freeing or missing unregisters.
