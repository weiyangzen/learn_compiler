# Research: sources/linux/tools/testing/selftests/ublk/test_shmemzc_03.sh

## Purpose
Validates filesystem verify path over loop target hugetlbfs shared-memory zero-copy. It specifically exercises `--shmem_zc` with a hugetlbfs file shared between fio and the ublk server.

## Important APIs/Data Structures
Uses `/proc/sys/vm/nr_hugepages`, `mount -t hugetlbfs`, `fallocate`, `_add_ublk_dev --shmem_zc --htlb`, fio memory mode `mmaphuge:<file>`, and explicit cleanup of the ublk device before unmounting hugetlbfs.

## Control Flow
Prepares the shmem_zc test, skips without fio or hugetlbfs, saves/restores hugepage count, mounts a temporary hugetlbfs, allocates a 4M shared file, creates the `loop` ublk device, runs _mkfs_mount_test` plus `_run_fio_verify_io` against a mounted test file, deletes the device, removes the hugepage file, unmounts, restores hugepage count, and reports.

## Dependencies
Sources `test_common.sh` from the same directory for `_prep_test`, `_cleanup_test`, `_add_ublk_dev`, `_check_add_dev`, backing-file setup, fio wrappers, feature probes, and result reporting. It interacts with `/dev/ublkb*`, sysfs ublk state, and external tools when noted. Requires root access to adjust hugepages and mount hugetlbfs plus `fio` hugepage mmap support.

## Integration Points
Covers the ublk shared-memory zero-copy path where kernel/user buffers are matched by shared PFNs instead of socket fd passing. Loop variants also integrate backing files and filesystem paths.

## Risks
Changing global hugepage count is invasive and must be restored on interruption. Mount/unmount ordering is important because the daemon may hold mappings. Hugepage availability and permissions can make the test skip or fail outside controlled environments.

## Test/Build Signals
Executed through the ublk selftest harness. Success is the final `_show_result` status; missing tools or unsupported kernel features use `UBLK_SKIP_CODE`. These scripts generally require root privileges, the ublk control program, and a kernel with the target ublk feature enabled. Passing is a zero fio/helper status and successful teardown of device, mount, temporary file, and hugepage count.
