# Research: sources/linux/fs/ocfs2/cluster/sys.h

## Purpose
This header declares the OCFS2 cluster sysfs lifecycle functions implemented by `sys.c`.

## Important APIs and Data Structures
`o2cb_sys_init()` creates the o2cb sysfs hierarchy and masklog controls. `o2cb_sys_shutdown()` removes them. No data structures are exposed.

## Control Flow
Nodemanager module init calls `o2cb_sys_init()` after cluster configfs and network/heartbeat initialization. Module exit calls `o2cb_sys_shutdown()` before tearing down lower-level cluster services.

## Dependencies
The header has only an include guard and function prototypes. Implementation depends on sysfs/kset and masklog support.

## Integration Points
`nodemanager.c` includes this header for module lifecycle integration. Userspace observes the resulting sysfs files under `/sys/fs/o2cb`.

## Risks
Callers must pair init and shutdown and avoid shutdown after a failed init path that never created the kset. Since sysfs publication is part of the cluster ABI, failures during init should abort module setup cleanly.

## Test and Build Signals
Build signals include nodemanager compiling against the declarations. Runtime signals include successful sysfs hierarchy creation and cleanup as part of nodemanager module load/unload.
