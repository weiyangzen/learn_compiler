# Research: sources/linux/tools/testing/selftests/cgroup/test_cpuset_v1_base.sh

## Purpose
This script performs basic read/write validation for cgroup v1 cpuset interfaces. It confirms that common cpuset control files accept selected values and report the same values afterward.

## Important APIs/Data Structures
The main helpers are `skip_test()` and `write_test()`. `ITF_MATRIX` lists interface names, write values, expected values, and whether the interface is root-only.

## Control Flow
The script requires root, finds the mounted cgroup v1 cpuset hierarchy, creates a `test$$` child cpuset, and iterates `ITF_MATRIX`. Root-only files are written at the cpuset root; other files are written in the temporary child. The child directory is removed on success.

## Dependencies
It depends on bash, cgroup v1 cpuset being mounted, root privileges, and classic cpuset files such as `cpuset.cpus`, `cpuset.mems`, `cpuset.memory_migrate`, and `cpuset.sched_load_balance`.

## Integration Points
This is the v1 counterpart to newer cpuset v2 tests and runs as a standalone shell kselftest script.

## Risks
The test assumes CPU `0-1` and memory node `0` are valid in the environment. It does not install a trap for cleanup on mid-test failure, so a failing run can leave `test$$` behind.

## Test/Build Signals
It exits 0 and prints `Test PASSED` on success, exits 4 for skips, and exits 1 when a write/read check fails.
