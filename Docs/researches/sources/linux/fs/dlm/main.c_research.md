# Research: sources/linux/fs/dlm/main.c

## Purpose
This is the DLM module entry and exit file. It wires together memory caches, communications, lockspace management, configfs, debugfs, userspace devices, POSIX lock support, and the module workqueue.

## Important APIs/Data Structures
The main global is `struct workqueue_struct *dlm_wq`, exported within the module for generic DLM work. `init_dlm()` and `exit_dlm()` are registered with `module_init()` and `module_exit()`. The file exports core DLM symbols: `dlm_new_lockspace`, `dlm_release_lockspace`, `dlm_lock`, and `dlm_unlock`.

## Control Flow
Initialization proceeds in dependency order: memory caches, midcomms init, lockspace init, config init, debugfs registration, user devices, plock device, and finally `dlm_wq` allocation. Each failure label unwinds only the subsystems that have already started. Exit destroys the workqueue first, then tears down plock, user devices, config, lockspace, midcomms, debugfs, and memory caches.

## Dependencies
It depends on DLM internal modules through `lockspace.h`, `lock.h`, `user.h`, `memory.h`, `config.h`, and `midcomms.h`, plus Linux module and workqueue infrastructure. It enables DLM tracepoint definitions before including `trace/events/dlm.h`.

## Integration Points
This file is the integration point for DLM as a loadable or built-in kernel subsystem. Files that allocate DLM objects rely on `dlm_memory_init()` having succeeded, and lockspace/userspace operations rely on the devices and config layers initialized here.

## Risks
Unwind ordering is important because several subsystems allocate objects or register callbacks into earlier subsystems. Destroying `dlm_wq` before all users stop would be unsafe, so exit relies on DLM lockspaces and users being quiescent by module removal time.

## Test/Build Signals
Build signals include module metadata and exported symbols resolving. Runtime signals include `DLM installed` on successful module initialization, clean error returns from init labels when a subsystem registration fails, and no pending work or cache leaks during module unload.
