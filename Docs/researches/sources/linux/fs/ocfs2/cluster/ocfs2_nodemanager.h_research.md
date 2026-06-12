# Research: sources/linux/fs/ocfs2/cluster/ocfs2_nodemanager.h

## Purpose
This header defines user/kernel ABI constants for the OCFS2 nodemanager module: API revision, node limits, invalid-node sentinel, maximum names, and maximum global heartbeat regions.

## Important APIs and Data Structures
`O2NM_API_VERSION` is the exported interface revision shown through sysfs. `O2NM_MAX_NODES` and `O2NM_INVALID_NODE_NUM` are both 255, reserving 255 as invalid while allowing node numbers below it. `O2NM_MAX_NAME_LEN` is 64. `O2NM_MAX_REGIONS` is 32 and is explicitly compatibility-sensitive for DLM/global heartbeat.

## Control Flow
Nodemanager uses these constants to validate configfs attributes, size node arrays and bitmaps, expose the interface revision, and limit global heartbeat region allocation.

## Dependencies
The header has no implementation dependencies beyond standard kernel preprocessing. It is included by both internal nodemanager headers and sysfs code.

## Integration Points
`sys.c` exposes `O2NM_API_VERSION`. `nodemanager.h` sizes node structures and bitmaps. `heartbeat.c` sizes live-node and region bitmaps and enforces the maximum global heartbeat region count.

## Risks
Changing `O2NM_MAX_REGIONS` can break DLM compatibility, as the file warns. Changing node limits or name length affects configfs ABI, on-disk heartbeat slot assumptions, and userspace tooling.

## Test and Build Signals
Build signals are widespread successful compilation of cluster components against the constants. Runtime signals include sysfs interface revision matching userspace expectations, rejection of node number 255 as invalid, and global heartbeat refusing more than 32 regions.
