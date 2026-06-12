# Research: sources/linux/drivers/edac/debugfs.c

## Purpose
This file implements EDAC debugfs support, mainly for synthetic memory-controller error injection and for lightweight helper wrappers that other EDAC code can use to create debugfs nodes under the EDAC hierarchy.

## Important APIs/data structures
- Global `edac_debugfs`: top-level debugfs directory for all EDAC debug state.
- `edac_fake_inject_write()`: write handler that synthesizes CE or UE events against a selected `mem_ctl_info` using the generic EDAC MC reporting path.
- `edac_create_debugfs_nodes()`: per-`mci` setup helper that exposes fake injection layer selectors, UE/CE mode, and error count controls.
- Wrapper exports:
  - `edac_debugfs_create_dir()`
  - `edac_debugfs_create_dir_at()`
  - `edac_debugfs_create_file()`
  - `edac_debugfs_create_x8()/x16()/x32()`

## Control flow
- `edac_debugfs_init()` creates the top-level `debugfs/edac` directory during EDAC core setup.
- When an MC is registered, `edac_create_debugfs_nodes()` creates a subdirectory named after `mci->dev.kobj.name`, then emits files for each memory hierarchy layer plus CE/UE mode and count controls.
- Writing to `fake_inject` enters `edac_fake_inject_write()`, which reads the selected layers/count/mode from `mci`, logs a debug message, and calls `edac_mc_handle_error()` with a fake message string.
- `edac_debugfs_exit()` removes the entire EDAC debugfs tree recursively.

## Dependencies
- Debugfs infrastructure from the kernel VFS/debugfs layer.
- EDAC MC core definitions, especially `struct mem_ctl_info`, `to_mci()`, `edac_layer_name`, and `edac_mc_handle_error()`.
- `str_plural()` from `<linux/string_choices.h>` for readable kernel log messages.

## Integration points
- The fake injection path deliberately goes through the generic EDAC core, so it exercises counter updates, sysfs-visible statistics, tracepoints, and log formatting.
- The injected path does not exercise hardware-specific decode code; the file explicitly warns that it tests core handling, not device-specific register parsing.
- Other EDAC drivers can attach driver-specific debugfs nodes under the common EDAC root using the exported wrappers.

## Risks
- Because this bypasses hardware decode, a passing injection test can still leave driver-specific fault parsing broken.
- The file trusts `mci->fake_inject_layer[]` and related state to be sensible; invalid choices are only constrained indirectly by the core reporting logic.
- Debugfs is not a stable userspace ABI, so these controls are intended for kernel debugging rather than production tooling.

## Test/build signals
- Functionality is visible only when debugfs is mounted and the EDAC core has initialized its debugfs root.
- The exported wrapper symbols are a build-time signal that other EDAC drivers may depend on this file.
- Manual validation is straightforward: write to the `fake_inject` file under an MC’s debugfs directory and confirm EDAC counters/logs increment.
