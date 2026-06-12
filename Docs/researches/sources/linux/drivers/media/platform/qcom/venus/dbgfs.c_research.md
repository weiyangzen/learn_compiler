# Research: sources/linux/drivers/media/platform/qcom/venus/dbgfs.c

## Purpose
This file creates and removes Venus debugfs entries. It exposes firmware debug verbosity and optional system-error fault injection.

## Important APIs/Data Structures
The public functions are `venus_dbgfs_init()` and `venus_dbgfs_deinit()`. With `CONFIG_FAULT_INJECTION`, it declares `venus_ssr_attr`, which is paired with the header's `venus_fault_inject_ssr()` helper. It stores the debugfs root in `core->root`.

## Control Flow
Initialization creates `/sys/kernel/debug/venus`, adds an `fw_level` x32 entry backed by `venus_fw_debug`, and conditionally adds a `fail_ssr` fault-injection attribute. Deinitialization removes the tree recursively.

## Dependencies
The file depends on debugfs, fault injection, and `struct venus_core` from `core.h`.

## Integration Points
`core.c` calls init after successful probe and deinit during removal. `venus_isr_thread()` consults fault injection through the header path to trigger subsystem restart behavior during interrupt handling.

## Risks
Debugfs creation failures are not checked, which is typical but means missing entries are silent. Fault injection can force disruptive recovery paths and should only be enabled intentionally. `venus_fw_debug` is global and affects firmware logging behavior across the driver.

## Test/Build Signals
Build coverage depends on `CONFIG_DEBUG_FS` and optional `CONFIG_FAULT_INJECTION`. Runtime signals are presence of debugfs entries, successful write/read of `fw_level`, and SSR recovery behavior when `fail_ssr` is configured.
