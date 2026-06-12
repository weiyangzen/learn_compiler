# Research: sources/linux/fs/cachefiles/main.c

## Purpose
`main.c` is the CacheFiles module entry point. It registers the `/dev/cachefiles` misc device, initializes optional error injection, creates the object slab cache, exposes the debug module parameter, and tears everything down at module exit.

## Important APIs and Data Structures
The global `unsigned cachefiles_debug` backs the `debug` module parameter. `struct kmem_cache *cachefiles_object_jar` is used by `interface.c` to allocate `struct cachefiles_object`. The local `cachefiles_dev` miscdevice is named `cachefiles` and points to `cachefiles_daemon_fops`.

Entry/exit functions are `cachefiles_init()` and `cachefiles_exit()`, registered by `fs_initcall()` and `module_exit()`.

## Control Flow
Initialization registers error injection first, registers the miscdevice second, then creates the object slab cache. If any step fails, it unwinds already registered pieces in reverse order. On success it logs "Loaded".

Exit destroys the object slab cache, deregisters the miscdevice, unregisters error injection, and logs "Unloading".

## Dependencies
This file depends on miscdevice infrastructure, slab cache creation, module parameter support, optional sysctl error injection, trace point creation through `CREATE_TRACE_POINTS`, and daemon file operations from `daemon.c`.

## Integration Points
The miscdevice is the userspace entry point for cachefilesd. The object jar is shared by object allocation and release in `interface.c`. Error injection registration links to `error_inject.c` when configured, or no-op stubs from `internal.h` otherwise.

## Risks
Initialization ordering matters because userspace can open the miscdevice after registration. If slab creation fails after misc registration, the cleanup path must remove the device. Module exit assumes active users have been released by normal kernel module reference handling through file operations ownership.

## Test and Build Signals
Build signals include successful module linkage and tracepoint generation. Runtime signals include `/dev/cachefiles` appearing, `debug` parameter availability under module sysfs, object allocation success during first cache bind, and clean module unload after cache unbind.
