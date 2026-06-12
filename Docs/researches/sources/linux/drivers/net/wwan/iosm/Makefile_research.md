# Research: sources/linux/drivers/net/wwan/iosm/Makefile

## Purpose
`drivers/net/wwan/iosm/Makefile` defines the object list for the Intel IOSM WWAN driver module. It composes `iosm.o` from IPC task, memory, PCIe, protocol, mux, devlink, flash, coredump, and optional debugfs/trace objects.

## Important APIs and Data Structures
The main kbuild variable is `iosm-y`, listing mandatory object files. Relevant listed files in this work item are `iosm_ipc_chnl_cfg.o`, `iosm_ipc_devlink.o`, and `iosm_ipc_coredump.o`. `iosm-$(CONFIG_WWAN_DEBUGFS)` conditionally adds `iosm_ipc_debugfs.o` and `iosm_ipc_trace.o`. `obj-$(CONFIG_IOSM) := iosm.o` emits the final driver object.

## Control Flow
Kbuild expands `iosm-y` into the constituent objects for `iosm.o`. If `CONFIG_WWAN_DEBUGFS` is set, the debugfs and trace objects are included; otherwise stubs from headers must satisfy callers.

## Dependencies
This Makefile depends on `CONFIG_IOSM` from the top-level WWAN Kconfig and `CONFIG_WWAN_DEBUGFS` from WWAN debugfs configuration. It assumes all listed `.c` files exist in the IOSM directory.

## Integration Points
The devlink/coredump files in this work item are always built with IOSM. The debugfs `.c` file is only built when `CONFIG_WWAN_DEBUGFS` is enabled, while `iosm_ipc_debugfs.h` provides no-op inline definitions otherwise.

## Risks
Ordering in `iosm-y` does not usually control runtime init order, but missing objects create unresolved symbols across the IOSM driver. Optional debugfs code must remain guarded so non-debugfs builds do not reference relay/debugfs-only implementation symbols.

## Test/Build Signals
Build checks should compile `CONFIG_IOSM=m` with `CONFIG_WWAN_DEBUGFS=y` and `n`. Link signals include all IOSM symbols resolving into `iosm.o`, especially devlink, coredump, channel config, and optional debugfs trace initialization.
