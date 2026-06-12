# Research: sources/linux/fs/orangefs/orangefs-debug.h

## Purpose
This header centralizes OrangeFS debug mask definitions for the gossip logging facility. It prevents bit collisions between debugging categories used throughout the OrangeFS kernel code.

## Important APIs and Data Structures
The file defines masks such as `GOSSIP_SUPER_DEBUG`, `GOSSIP_INODE_DEBUG`, `GOSSIP_FILE_DEBUG`, `GOSSIP_DIR_DEBUG`, `GOSSIP_UTILS_DEBUG`, `GOSSIP_WAIT_DEBUG`, `GOSSIP_ACL_DEBUG`, `GOSSIP_DCACHE_DEBUG`, `GOSSIP_DEV_DEBUG`, `GOSSIP_NAME_DEBUG`, `GOSSIP_BUFMAP_DEBUG`, `GOSSIP_CACHE_DEBUG`, `GOSSIP_DEBUGFS_DEBUG`, `GOSSIP_XATTR_DEBUG`, `GOSSIP_INIT_DEBUG`, and `GOSSIP_SYSFS_DEBUG`. It also defines `GOSSIP_NO_DEBUG`, `GOSSIP_MAX_NR`, and `GOSSIP_MAX_DEBUG`.

## Control Flow
The header has no executable control flow. Debugfs code maps human-readable strings to these masks, and runtime logging checks the selected mask before emitting category-specific diagnostics.

## Dependencies
In-kernel builds include Linux integer types and kernel helpers. Non-kernel inclusion falls back to `<stdint.h>` and defines `ARRAY_SIZE`, making the mask list usable in shared contexts.

## Integration Points
Most OrangeFS implementation files use these masks through `gossip_debug()`. `orangefs-debugfs.c` maps masks to keywords and exposes them through debugfs and device ioctls. `orangefs-mod.c` accepts a module debug-mask parameter that feeds the same mask space.

## Risks
Adding a new debug category requires updating both this mask list and debugfs keyword mapping. `GOSSIP_MAX_NR` and `GOSSIP_MAX_DEBUG` must stay consistent with the highest assigned bit to keep `"all"` semantics correct.

## Test and Build Signals
Build validation is successful inclusion from both kernel and any shared protocol/debug contexts. Runtime validation includes setting individual debug keywords and `"all"` through debugfs or module parameters and observing only the expected OrangeFS logging categories.
