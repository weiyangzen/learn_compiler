# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/Makefile

## Purpose
`hinic3/Makefile` defines how the third-generation Huawei HiNIC driver is built. It maps `CONFIG_HINIC3` to the final `hinic3.o` module/object and lists every compilation unit that composes the driver.

## Important APIs/Data Structures
The build target is `obj-$(CONFIG_HINIC3) += hinic3.o`. The `hinic3-objs` variable aggregates command queue, common helpers, event queues, ethtool, filtering, hardware configuration, hardware communication, hardware device/interface, IRQ, low-level driver, main, mailbox, management, netdev ops, NIC config/I/O, queue common, RSS, Rx, Tx, and WQ objects.

## Control Flow
The file is build-system control flow only. When `CONFIG_HINIC3` is enabled, Kbuild compiles each listed object and links them into `hinic3.o`. When disabled, none of these objects are built through this Makefile.

## Dependencies
It depends on the Kconfig symbol and on the presence of all listed source files. Ordering in `hinic3-objs` does not define runtime initialization order, but missing object entries would create unresolved symbols or silently omit functionality.

## Integration Points
It connects the source directory to the kernel networking build. The listed `hinic3_cmdq.o` and `hinic3_common.o` correspond to source files in this work item; the other objects provide the broader driver implementation that consumes their APIs.

## Risks
The main maintenance risk is drift between new source files and the object list. Removing or renaming any listed file without updating the Makefile breaks the build. Conversely, forgetting to add a new implementation file can leave declared functions unresolved at link time.

## Test/Build Signals
Signals include successful `make M=.../hinic3` module builds, link completion for `hinic3.o`, and no unresolved symbols from the command queue/common helpers or omitted object files.
