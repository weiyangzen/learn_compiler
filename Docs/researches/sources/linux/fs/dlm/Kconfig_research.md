# Research: sources/linux/fs/dlm/Kconfig

## Purpose
Defines configuration options for the kernel Distributed Lock Manager and optional debugfs diagnostics.

## Important APIs/Data Structures
`menuconfig DLM` is a tristate depending on `INET`, `SYSFS`, and `CONFIGFS_FS`. `config DLM_DEBUG` is a boolean depending on `DLM`.

## Control Flow
Kconfig enables the DLM module/built-in object when dependencies are met. Enabling `DLM_DEBUG` causes debugfs support to be built by the DLM Makefile.

## Dependencies
DLM requires network support and configfs/sysfs infrastructure. Debug output additionally requires the DLM core and later integrates with debugfs code.

## Integration Points
The selected symbols drive `fs/dlm/Makefile`, making core DLM objects and optional `debug_fs.o` available.

## Risks
Dependency mismatch would produce build failures in configfs/sysfs or networking code. Debug support exposes internal DLM lockspace/resource state and must remain gated by the debug option.

## Test/Build Signals
Configuration signal is `CONFIG_DLM=m/y` producing `dlm.o`; `CONFIG_DLM_DEBUG=y` adds debugfs diagnostics.
