# Research: sources/linux/tools/testing/selftests/kvm/x86/nx_huge_pages_test.sh

## Purpose
Provides privileged setup and cleanup for `nx_huge_pages_test`, configuring KVM NX huge-page parameters and host hugepage count before invoking the binary.

## Important APIs/Data Structures
Uses sysfs files under `/sys/module/kvm/parameters/` for `nx_huge_pages`, `nx_huge_pages_recovery_ratio`, and recovery period, plus `/sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages`. It passes magic token `887563923` to the binary.

## Control Flow
The script snapshots original sysfs values, defines a `do_sudo` wrapper, verifies write permission through `sudo_echo`, then sets NX huge pages and reclaim parameters and adds three huge pages. It runs the binary with CAP_SYS_BOOT when root or `setcap` succeeds, then runs without CAP_SYS_BOOT for non-root users. Finally it restores every saved sysfs value and exits with the binary's status.

## Dependencies
Requires bash, sudo or root privileges, writable sysfs KVM parameters, hugepage sysfs, and optionally `setcap`.

## Integration Points
Coordinates host environment for the C selftest and exercises permission-sensitive VM disablement paths.

## Risks
If interrupted outside normal shell exit handling, sysfs restoration may not run. The script uses `set -e` inside a subshell but no trap.

## Test/Build Signals
Successful setup runs the binary at least once and restores original module parameter and hugepage values.
