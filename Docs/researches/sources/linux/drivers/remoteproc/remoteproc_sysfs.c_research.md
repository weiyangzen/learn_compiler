# Research: sources/linux/drivers/remoteproc/remoteproc_sysfs.c

## Purpose
This file exposes the remoteproc device class and stable sysfs attributes for userspace control/inspection of remote processors. It provides recovery, coredump, firmware, state, and name attributes.

## Important APIs/Data Structures
The primary exported object is `const struct class rproc_class`; lifecycle functions are `rproc_init_sysfs()` and `rproc_exit_sysfs()`. Attribute handlers operate on `struct rproc` through `container_of(dev, struct rproc, dev)`. String lookup tables map coredump mechanisms and remoteproc states to userspace-visible text.

## Control Flow
Class registration installs attribute groups for every remoteproc device. Read handlers return current recovery, coredump, firmware, state, and name values. Write handlers parse exact sysfs strings: `recovery` accepts `enabled`, `disabled`, and `recover`; `coredump` accepts `disabled`, `enabled`, and `inline`; `firmware` calls `rproc_set_firmware()`; `state` accepts `start`, `stop`, and `detach`, dispatching to `rproc_boot()`, `rproc_shutdown()`, or `rproc_detach()`. `rproc_is_visible()` downgrades mutable attributes to read-only when `rproc->sysfs_read_only` is set.

## Dependencies
The file depends on the public remoteproc API, slab/sysfs helpers, and internal declarations for class registration. It calls core lifecycle and recovery functions implemented in `remoteproc_core.c`.

## Integration Points
`remoteproc_core.c` sets `rproc->dev.class = &rproc_class` during allocation and calls `rproc_init_sysfs()`/`rproc_exit_sysfs()` at framework init/exit. Userspace tools can control firmware selection and lifecycle through these attributes. Debugfs exposes similar recovery and coredump controls for debugging.

## Risks
Changing firmware is only valid while offline, enforced by `rproc_set_firmware()`. Changing coredump mode while crashed returns `-EBUSY` to avoid racing dump/recovery state. The visibility helper contains a duplicated `firmware` check, which is harmless but suggests the read-only list should be reviewed carefully if attributes change. `state_store()` does not expose attach directly; attach is implicit when the state is `RPROC_DETACHED` and userspace writes `start`.

## Test/Build Signals
Build signal is successful `class_register(&rproc_class)`. Runtime signals include `/sys/class/remoteproc/remoteprocX/{coredump,recovery,firmware,state,name}`, correct string output for all states, expected boot/shutdown/detach logs after writes, and read-only permissions when drivers set `sysfs_read_only`.
