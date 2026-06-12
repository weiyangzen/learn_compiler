# Research: sources/linux/tools/testing/selftests/livepatch/test_modules/test_klp_syscall.c

## Purpose
Livepatch module that replaces the architecture-specific `getpid` syscall wrapper and tracks when selected PIDs execute the patched function.

## Important APIs/Data Structures
Defines architecture `FN_PREFIX`, module parameter array `klp_pids`, `npids_pending`, mutex `kpid_mutex`, sysfs read-only `npids`, replacement `lp_sys_getpid`, and `klp_func` targeting `sys_getpid`.

## Control Flow
Init creates `/sys/kernel/test_klp_syscall/npids`, records initial pending count, and enables the patch. The replacement syscall decrements pending count when current PID matches an entry, then returns `task_tgid_vnr(current)`. Exit drops the kobject.

## Dependencies
Depends on livepatch core, sysfs/kobject APIs, scheduler current task, and architecture syscall symbol naming.

## Integration Points
Driven by `test-syscall.sh` with PIDs from `test_klp-call_getpid`.

## Risks
The PID array is sized by `NR_CPUS`; script caps helper count but architecture or CPU-count assumptions need attention. Target symbol prefixes are architecture-specific.

## Test/Build Signals
Success is `npids` reaching zero after helpers run through the patched syscall and normal livepatch transition logs.
