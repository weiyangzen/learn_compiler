# Research: sources/linux/drivers/net/wireless/ti/wl12xx/debugfs.h

## Purpose
`debugfs.h` declares the wl12xx debugfs initialization hook.

## Important APIs/Data Structures
The single API is `wl12xx_debugfs_add_files(struct wl1271 *wl, struct dentry *rootdir)`, which adds chip-specific firmware statistics entries under the wlcore debugfs root.

## Control Flow
There is no executable control flow in the header. It exposes the debugfs hook consumed by `main.c`.

## Dependencies
The prototype references `struct wl1271` and `struct dentry`, whose declarations are supplied by surrounding wlcore/Linux debugfs includes in consumers.

## Integration Points
`main.c` stores this function pointer in `wl12xx_ops.debugfs_init`; `debugfs.c` implements it.

## Risks
Prototype drift would break the wlcore ops assignment. Because debugfs is optional in many builds, consumers must tolerate configurations where debugfs support is compiled differently by wlcore.

## Test/Build Signals
Compilation of `main.c` and `debugfs.c` validates the hook. Runtime signal is creation of wl12xx-specific debugfs stats files.
