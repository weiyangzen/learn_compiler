# Research: sources/linux/tools/testing/selftests/pid_namespace/pid_max.c

## Purpose
Tests `pid_max` enforcement in simple and nested PID namespaces, including ancestor namespace limits and PID wrap behavior.

## Important APIs/Data Structures
Uses helper `do_clone()`, callbacks `pid_max_cb()`, `pid_max_nested_inner()`, `pid_max_nested_outer()`, `pid_max_nested_limit_inner()`, and `pid_max_nested_limit_outer()`. Test cases are `pid_max_simple`, `pid_max_nested_limit`, and `pid_max_nested`.

## Control Flow
Each test clones into new PID and mount namespaces, remounts `/proc`, writes a small value to `/proc/sys/kernel/pid_max`, then forks enough children to verify new PIDs do not exceed configured limits. Nested tests fill an outer namespace near its limit before creating an inner namespace and verifying the outer limit still constrains allocation.

## Dependencies
Depends on `clone()` or `__clone2`, PID and mount namespaces, mounting procfs, write access to `/proc/sys/kernel/pid_max` inside the namespace, and `wait_for_pid()` from pidfd helpers.

## Integration Points
Exercises PID allocator behavior through procfs sysctl configuration in namespace-scoped environments.

## Risks
The tests create hundreds of processes and require namespace permissions. Incorrect cleanup or unexpected fork failures can leave the test reporting generic failures. The hard-coded limits assume kernel reserved-PID behavior remains compatible.

## Test/Build Signals
Kselftest passes when all child clone callbacks exit 0. Failures print messages for proc mount, pid_max write, unexpected PID values, or unexpected process creation beyond limits.
