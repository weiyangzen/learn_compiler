# Research: sources/linux/fs/ocfs2/cluster/sys.c

## Purpose
This file implements the OCFS2 cluster sysfs root under `/sys/fs/o2cb`. It exposes the nodemanager interface revision and initializes the masklog sysfs subtree.

## Important APIs and Data Structures
Public functions are `o2cb_sys_init()` and `o2cb_sys_shutdown()`. The file defines a `interface_revision` kobject attribute backed by `version_show()`, an attribute group containing it, and a static `o2cb_kset`.

## Control Flow
Initialization creates the `o2cb` kset under `fs_kobj`, creates the interface revision attribute group, then calls `mlog_sys_init()` to register logging mask controls under the same kset. On any init failure it unregisters the kset. Shutdown first removes masklog sysfs state and then unregisters the o2cb kset.

## Dependencies
The file depends on Linux kobject, kset, sysfs, module, and filesystem sysfs infrastructure. It uses `O2NM_API_VERSION` from `ocfs2_nodemanager.h` and masklog sysfs setup/teardown.

## Integration Points
`nodemanager.c` calls `o2cb_sys_init()` during module initialization after configfs registration and calls `o2cb_sys_shutdown()` during module exit. User space reads `interface_revision` and writes masklog attributes below this hierarchy.

## Risks
The error path unregisters the kset but does not separately remove a successfully created attribute group before masklog failure; current kset teardown must clean owned sysfs state. Shutdown assumes masklog was initialized before being called. The interface revision is ABI-significant for userspace tooling.

## Test and Build Signals
Build signals include linkage with masklog and nodemanager constants. Runtime signals include `/sys/fs/o2cb/interface_revision` showing the expected API version, `/sys/fs/o2cb/logmask` creation, and clean removal on module unload or init failure.
