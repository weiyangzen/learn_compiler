# Research: sources/linux/tools/testing/selftests/namespaces/listns_test.c

## Purpose
This file provides baseline functional coverage for the `listns()` syscall. It checks global listing, namespace type filtering, pagination, `LISTNS_CURRENT_USER`, active-only semantics, specific user namespace ownership queries, hierarchical visibility, and basic error handling.

## Important APIs/Data Structures
All tests use `struct ns_id_req` and `sys_listns()`. Namespace IDs are represented as `__u64` arrays. The tests also use `ioctl(NS_GET_ID)` to obtain namespace IDs from `/proc/self/ns/...`, `open_by_handle_at()` with an nsfs handle in one type-checking path, and `setup_userns()` for user namespace setup.

## Control Flow
Simple tests call `listns()` directly and assert nonzero or nonnegative counts. Pagination tests call once with a small buffer, set `req.ns_id` to the last returned ID, and call again, expecting monotonic IDs. Lifecycle tests fork children that create namespaces, report IDs, and stay alive until the parent lists them. After child exit, the parent verifies the reported namespace is absent. Error coverage exercises invalid flags, null result buffers, invalid spare fields, and huge result counts.

## Dependencies
The file depends on kselftest, procfs namespace entries, `../filesystems/utils.h`, Linux nsfs UAPI, and the local `wrappers.h` syscall shim. Some paths require namespace creation permissions.

## Integration Points
This is the main behavior smoke test for `listns()`. Other files specialize in permission checks, invalid buffer behavior, active-reference leaks, pagination regressions, or stress, but they all rely on the same request structure and wrapper semantics tested here.

## Risks
Global namespace counts vary by host, so tests mainly assert relative properties and nonzero IDs. Some namespace creation failures are handled as skips, while others are assertions depending on where setup fails. The type verification path only attempts to reopen a limited number of returned network namespace IDs and tolerates inability to open them.

## Test/Build Signals
`ENOSYS` is treated as `listns()` unsupported. Passing signals include positive global listings, monotonic pagination, absence of inactive namespaces after child exit, successful listing by specific user namespace ID, and `EINVAL` for invalid request fields.
