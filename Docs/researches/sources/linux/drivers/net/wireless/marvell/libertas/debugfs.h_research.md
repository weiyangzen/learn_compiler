# Research: sources/linux/drivers/net/wireless/marvell/libertas/debugfs.h

## Purpose
This header declares the Libertas debugfs lifecycle hooks. It lets common driver setup and teardown create or remove global and per-device debugfs entries without exposing the file-operation implementation.

## Important APIs/Data Structures
The declarations are `lbs_debugfs_init`, `lbs_debugfs_remove`, `lbs_debugfs_init_one`, and `lbs_debugfs_remove_one`. The per-device functions take `struct lbs_private *` and, for init, a `struct net_device *`.

## Control Flow
There is no executable control flow in the header. The intended sequence is global init during module/common setup, per-device init after a netdev/private state exists, per-device removal during card teardown, and global removal during module/common teardown.

## Dependencies
The header relies on including users having visible declarations for `struct lbs_private` and `struct net_device`. It has no includes of its own beyond the include guard.

## Integration Points
Libertas main lifecycle code includes this header to wire debugfs into card add/remove paths. The implementation in `debugfs.c` uses command helpers and private state to back the files.

## Risks
The header does not provide stubs, so builds including it must also link `debugfs.o`. Callers must keep init/remove balanced to avoid stale dentries or leaked per-device debugfs state.

## Test/Build Signals
Build signal is successful linkage of the four lifecycle functions. Runtime signal is clean creation/removal of `/sys/kernel/debug/lbs_wireless/<netdev>` entries across repeated device probe and removal.
