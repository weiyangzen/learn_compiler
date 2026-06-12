# Research: sources/linux/tools/perf/tests/workloads/landlock.c

## Purpose
This workload issues `landlock_add_rule` syscalls with representative filesystem and network rule arguments so `perf trace` can test enum and structure argument augmentation, especially with BTF.

## Important APIs/data structures
The file defines fallback syscall number `__NR_landlock_add_rule`, fallback Landlock constants, `struct landlock_path_beneath_attr`, and `struct landlock_net_port_attr` when system headers are too old. The workload entry is `landlock()`.

## Control flow
`landlock()` constructs fixed path-beneath and net-port rule structures, then calls `syscall(__NR_landlock_add_rule, fd, rule_type, attr, flags)` twice: once for `LANDLOCK_RULE_PATH_BENEATH` and once for `LANDLOCK_RULE_NET_PORT`. It does not inspect syscall return values because argument tracing is the goal.

## Dependencies
It depends on `syscall()`, Linux integer types, and perf workload registration. It intentionally avoids depending on a modern `<linux/landlock.h>` by providing local fallback definitions.

## Integration points
Perf trace tests can intercept the two syscall entries and verify pretty-printing or augmentation of enum-like Landlock rule types and pointed-to attribute structures.

## Risks
The syscall may fail on kernels without Landlock or with different policy expectations, but failure is acceptable for tracing arguments. Hardcoded syscall numbers are architecture-sensitive in general, though this workload uses the common fallback needed by perf's test environment.

## Test/build signals
Build success confirms local fallback types are sufficient. Runtime success is simply reaching return `0` after issuing both syscalls.
