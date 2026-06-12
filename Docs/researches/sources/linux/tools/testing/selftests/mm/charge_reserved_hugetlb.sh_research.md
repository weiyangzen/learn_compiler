# Research: sources/linux/tools/testing/selftests/mm/charge_reserved_hugetlb.sh

## Purpose
This script tests hugetlb cgroup accounting for reserved and faulted huge pages across cgroup v1/v2, mapping methods, private/shared modes, populate/write modes, and reservation behavior.

## Important APIs/Data Structures
It uses hugetlb cgroup files such as `hugetlb.${MB}MB.limit_in_bytes`, `rsvd.limit_in_bytes`, `usage_in_bytes`, `current`, and v2 `max` variants. It mounts hugetlbfs at `/mnt/huge`, adjusts `/proc/sys/vm/nr_hugepages`, and invokes `write_hugetlb_memory.sh` with size/populate/write/cgroup/path/method/private/locking/reserve options.

## Control Flow
The script requires root and `killall`, determines cgroup version/path, defines cleanup and wait helpers, then repeatedly cleans state, allocates huge pages, creates test cgroups, mounts hugetlbfs, runs writer workloads, samples reservation/fault usage before and after, validates expected deltas, kills lingering writers, and restores huge page count. Test loops cover populate `''`/`-o`, methods 0/1/2, private `''`/`-r`, and reserve `''`/`-n`, with unsupported combinations skipped.

## Dependencies
It depends on cgroup hugetlb controllers, hugetlbfs, root, `write_hugetlb_memory.sh`, `killall`, `mount`, and enough memory for huge pages.

## Integration Points
The mm Makefile installs this as a `TEST_FILES` helper and includes `write_hugetlb_memory.sh` because this script requires it. It is typically driven by broader mm wrapper scripts.

## Risks
The script mutates cgroups, mounts, and global huge page count. A `continue` after the normal-with-write case makes later scripted scenarios unreachable in the current loop body. Some comparisons in multi-cgroup paths appear to compare page counts while earlier values are bytes, so those dormant paths need caution if re-enabled.

## Test/Build Signals
Pass prints `PASS` for executed cases and exits 0 after restoring `nr_hugepages`. Failures call `cleanup` and exit 1 with expected/actual accounting details. Skip exits 4 for missing root or `killall`.
