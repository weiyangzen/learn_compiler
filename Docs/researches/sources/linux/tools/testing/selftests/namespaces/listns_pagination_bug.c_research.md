# Research: sources/linux/tools/testing/selftests/namespaces/listns_pagination_bug.c

## Purpose
This is a focused regression test for a `listns()` pagination bug when a namespace type filter is used. It reproduces the case where the second page of results could look up the pagination cursor in the wrong namespace tree and return a namespace of the wrong type.

## Important APIs/Data Structures
The test uses `struct ns_id_req` with `ns_type = CLONE_NEWUSER`, `ns_id` as the pagination cursor, and small fixed arrays of `__u64` IDs. It relies on `setup_userns()` from `../filesystems/utils.h` to create child user namespaces and `sys_listns()` from `wrappers.h` for the syscall.

## Control Flow
The parent creates ten children. Each child creates a user namespace, signals readiness over a socketpair, and then waits. The parent calls `listns()` with a buffer of three IDs. If the first call fills the buffer, it sets `req.ns_id` to the last returned ID and calls `listns()` again with the same user namespace filter. The test only asserts that the second call succeeds, because the historical failure was a kernel memory error rather than a simple user-visible mismatch.

## Dependencies
The test depends on unprivileged or otherwise permitted user namespace creation, kselftest harness support, `listns()` availability, and the local filesystem utility helpers.

## Integration Points
This file is a narrow companion to `listns_test.c` pagination coverage. It specifically guards the interaction between cursor lookup and type-filtered namespace trees.

## Risks
If fewer than three user namespace IDs are returned, the pagination path is not exercised. Child cleanup is manual: failures while waiting for readiness or signaling exit kill remaining children and fail the test. Runtime user namespace policy can prevent the setup from reaching the regression path.

## Test/Build Signals
The main positive signal is that both first and second `listns()` calls return nonnegative values when enough user namespaces exist. `ENOSYS` skips the test. Kernel sanitizers would be expected to catch the original out-of-bounds condition if it regressed.
