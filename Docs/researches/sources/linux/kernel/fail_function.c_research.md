# Research: sources/linux/kernel/fail_function.c

## Purpose
This file implements debugfs-driven function error injection. It lets privileged debugfs users attach kprobes to functions listed as injectable and force selected return values when the fault-injection policy decides to fail.

## Important APIs and Data Structures
The main data structure is `struct fei_attr`, which combines a list node, `struct kprobe`, and configured return value. Global state includes `fei_attr_list`, `fei_lock`, `fei_fault_attr`, and `fei_debugfs_dir`. Important helpers include `adjust_error_retval()`, `fei_attr_new()`, `fei_retval_set()`, `fei_retval_get()`, `fei_kprobe_handler()`, `fei_write()`, and `fei_debugfs_init()`.

## Control Flow
Late init creates the `fail_function` fault-injection debugfs directory, an `injectable` symlink to the error-injection list, and an `inject` control file. Writing a symbol name validates it through kallsyms and the injectable list, allocates an attribute, registers a kprobe, creates a per-symbol `retval` file, and appends it to the active list. Writing `!symbol` removes one injection point; writing only whitespace removes all. When the kprobe fires and `should_fail()` returns true, the handler sets the register return value and overrides execution to return immediately.

## Dependencies
The implementation depends on debugfs, fault-injection attributes, kprobes, kallsyms, error-injection metadata, register helpers such as `regs_set_return_value()`, and `override_function_with_return()`. It uses seq_file operations to list currently injected functions and debugfs attribute helpers for per-function return values.

## Integration Points
Users interact through debugfs files under `fail_function`. The injectable-function policy comes from the error-injection list, while runtime interception is performed by kprobes. The dummy post-handler prevents kprobe jump optimization because optimized kprobes cannot safely support execution-path overriding.

## Risks
Only functions marked injectable should be accepted; otherwise forcing arbitrary returns could corrupt control flow. Return values must match the declared injectable error type, so `adjust_error_retval()` clamps NULL, errno, errno-or-NULL, and true-style returns. Debugfs files can outlive removal races, so getter/setter paths validate that the backing `fei_attr` is still in the active list under `fei_lock`.

## Test and Build Signals
Build success requires kprobes, debugfs, fault injection, kallsyms, and error-injection support. Runtime signals include valid symbols appearing in the seq listing, invalid or duplicate writes returning `-EINVAL`, `-ERANGE`, or `-EBUSY`, per-symbol `retval` rejecting incompatible values, and injected functions returning the configured value only when `should_fail()` selects a failure.
