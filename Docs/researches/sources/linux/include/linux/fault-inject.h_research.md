# Research: sources/linux/include/linux/fault-inject.h

## Purpose
This header defines the generic kernel fault-injection configuration object and helper APIs for deciding whether an operation should fail.

## Important APIs/Data Structures
`struct fault_attr` stores probability, interval, remaining times, space budget, verbosity, task filter, stack filters, counters, ratelimit state, and debugfs name. `FAULT_ATTR_INITIALIZER` and `DECLARE_FAULT_ATTR` initialize attributes. APIs include `setup_fault_attr`, `should_fail_ex`, `should_fail`, `fault_create_debugfs_attr`, `fault_config_init`, `should_fail_alloc_page`, and `should_failslab`.

## Control Flow
When `CONFIG_FAULT_INJECTION` is enabled, callers initialize a `fault_attr`, expose it through debugfs or configfs, and call `should_fail*()` at allocation or operation boundaries. When disabled, inline stubs return success/no-failure values.

## Dependencies
It depends on `linux/err.h`, `linux/types.h`, and conditionally on `linux/atomic.h`, `linux/configfs.h`, and `linux/ratelimit.h`.

## Integration Points
Memory allocation, slab allocation, usercopy, and subsystem-specific failure tests integrate through this shared policy layer.

## Risks
Misconfigured build stubs can hide test-only paths. Enabled injection must be guarded carefully so production code does not mistake test failures for real hardware or memory faults.

## Test/Build Signals
Important signals are builds with `CONFIG_FAULT_INJECTION`, debugfs/configfs variants, `CONFIG_FAIL_PAGE_ALLOC`, and `CONFIG_FAILSLAB`, plus runtime tests that verify probability, interval, and filter behavior.
