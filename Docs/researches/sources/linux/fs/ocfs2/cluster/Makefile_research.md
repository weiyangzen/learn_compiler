# Research: sources/linux/fs/ocfs2/cluster/Makefile

## Purpose
This Makefile builds the OCFS2 in-kernel cluster/nodemanager support object when `CONFIG_OCFS2_FS` is enabled. It defines the object composition for `ocfs2_nodemanager.o`.

## Important APIs and Data Structures
The main build target is `ocfs2_nodemanager.o`. Its object list includes `heartbeat.o`, `masklog.o`, `sys.o`, `nodemanager.o`, `quorum.o`, `tcp.o`, and `netdebug.o`.

## Control Flow
Kbuild adds `ocfs2_nodemanager.o` to the directory build through `obj-$(CONFIG_OCFS2_FS)`. The composite-object assignment then links the listed cluster components into that module/object.

## Dependencies
The file depends on the kernel Kbuild system and the `CONFIG_OCFS2_FS` configuration symbol. It assumes the cluster source files and their internal dependencies compile in the same directory.

## Integration Points
The built composite object provides nodemanager configfs, heartbeat, network transport, quorum, sysfs, masklog, and debugfs support used by OCFS2 cluster operation.

## Risks
Adding or removing cluster source files requires updating this object list. Omitting a required object can produce unresolved symbols at link time or missing runtime registration, while adding debug-related files unconditionally means their internal `#ifdef` guards must handle disabled debugfs/stats configurations.

## Test and Build Signals
Build signals include `ocfs2_nodemanager.o` linking successfully when `CONFIG_OCFS2_FS=y` or `m`, and being omitted when the feature is disabled. Runtime signals include nodemanager module initialization finding heartbeat, network, quorum, sysfs, and masklog symbols.
