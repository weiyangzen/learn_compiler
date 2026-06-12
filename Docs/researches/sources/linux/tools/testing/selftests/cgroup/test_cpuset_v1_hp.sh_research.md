# Research: sources/linux/tools/testing/selftests/cgroup/test_cpuset_v1_hp.sh

## Purpose
This script validates a cgroup v1 cpuset CPU hotplug case: when a cpuset loses all CPUs, tasks should be migrated out to an ancestor cpuset.

## Important APIs/Data Structures
It has a `skip_test()` helper and uses variables `CPUSET`, `TDIR`, `TASK`, and `NEWCS` to track the cpuset mount, temporary directory, background task, and observed `/proc/$pid/cpuset` path.

## Control Flow
The script requires root, finds the cgroup v1 cpuset mount, creates `test$$`, assigns CPU 1 and memory node 0, starts a sleeping task, moves that task into the cpuset, and verifies `/proc/$TASK/cpuset` shows the child. It then offlines CPU 1, brings it back online, and expects the task to have migrated to `/`.

## Dependencies
It depends on cgroup v1 cpuset, `/sys/devices/system/cpu/cpu1/online`, `/proc/$pid/cpuset`, and root privileges for task migration and CPU hotplug.

## Integration Points
This shell test covers v1 hotplug behavior not exercised by the v2 C cpuset permission test or partition-root script.

## Risks
It changes CPU 1 online state and assumes CPU 1 exists and can be offlined. Cleanup is minimal and failure before `rmdir` can leave the temporary cpuset or background `sleep` task.

## Test/Build Signals
Success prints `Test PASSED`. Skips use kselftest exit code 4. Failures report unexpected cpuset paths before or after CPU hotplug.
