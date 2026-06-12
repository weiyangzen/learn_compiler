# Research: sources/linux/fs/dlm/Makefile

## Purpose
Builds the composite DLM object and conditionally includes debugfs diagnostics.

## Important APIs/Data Structures
`obj-$(CONFIG_DLM) += dlm.o` selects the module or built-in object. `dlm-y` includes core objects such as `ast.o`, `config.o`, `dir.o`, `lock.o`, `lockspace.o`, communications, recovery, user, and utility code. `dlm-$(CONFIG_DLM_DEBUG) += debug_fs.o` adds debug support.

## Control Flow
Kbuild links all `dlm-y` objects into `dlm.o` when `CONFIG_DLM` is enabled and appends `debug_fs.o` only for `CONFIG_DLM_DEBUG`.

## Dependencies
Depends on Kconfig symbols from `Kconfig` and the internal object set implementing locking, membership, communications, recovery, and userspace APIs.

## Integration Points
Connects `ast.o` and `config.o` from this work item to the broader DLM subsystem object.

## Risks
The DLM object list is tightly coupled: callback, configfs, lockspace, communications, and recovery code share internal symbols. Removing or misordering object names can expose unresolved symbols or omit runtime functionality.

## Test/Build Signals
Expected build signal is a single `dlm.o` produced for DLM-enabled builds, with `debug_fs.o` included only when DLM debugging is configured.
