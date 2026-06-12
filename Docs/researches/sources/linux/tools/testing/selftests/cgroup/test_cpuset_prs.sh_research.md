# Research: sources/linux/tools/testing/selftests/cgroup/test_cpuset_prs.sh

## Purpose
This shell selftest validates cgroup v2 cpuset partition root state transitions. It drives `cpuset.cpus`, `cpuset.cpus.exclusive`, `cpuset.cpus.partition`, CPU hotplug, isolated CPU reporting, and scheduling-domain side effects through a large matrix.

## Important APIs/Data Structures
The script uses shell functions such as `skip_test()`, `cleanup()`, `pause()`, `console_msg()`, `test_partition()`, `test_effective_cpus()`, and `test_add_proc()`. The central data structure is `TEST_MATRIX`, whose compact rows describe old and new cpuset states, expected failures, effective CPU lists, partition states, and isolated CPU expectations.

## Control Flow
The script requires root, locates the cgroup v2 mount, checks at least eight CPUs, optionally enables scheduler verbose logging, enables `+cpuset`, and verifies the environment is not already using conflicting child cpusets. It then creates test hierarchies, applies matrix operations, observes effective CPU and partition output, and restores CPU online state and debug settings in cleanup.

## Dependencies
It depends on bash, `mount`, `awk`, `lscpu`, `grep`, `sed`, cgroup v2 cpuset files, `/sys/devices/system/cpu/*/online`, optional `/sys/kernel/debug/sched/verbose`, and the built `wait_inotify` helper path.

## Integration Points
This script is part of the cgroup selftests suite and complements the C cpuset permission test. It directly manipulates the live cgroup v2 root hierarchy and CPU hotplug sysfs.

## Risks
It changes CPU online state and scheduler debug flags, so cleanup is critical. It skips if boot-isolated CPUs overlap the CPUs under test or if existing child cgroup cpuset usage conflicts with partition creation. Timing delays are adjustable because verbose scheduler logging can slow state propagation.

## Test/Build Signals
Success prints `Test PASSED`; skip exits with kselftest code 4. Failures show mismatched `cpuset.cpus.effective`, `cpuset.cpus.partition`, `cgroup.procs` errors, or isolated CPU state.
