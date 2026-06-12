# Research: sources/linux/tools/testing/selftests/filesystems/statmount/statmount_test_ns.c

## Purpose
This selftest validates mount namespace ids reported by `statmount()` and external namespace traversal with `listmount()`.

## Important APIs/Data Structures
It defines result constants `NSID_PASS`, `NSID_FAIL`, `NSID_SKIP`, and `NSID_ERROR`. Helpers include `handle_result()`, `get_mnt_ns_id()`, `_test_statmount_mnt_ns_id()`, `_test_statmount_mnt_ns_id_by_fd()`, and `validate_external_listmount()`.

## Control Flow
`main()` checks statmount support, sets a two-test plan, then runs namespace-id tests in forked children. One path enters a user namespace, compares `STATMOUNT_MNT_NS_ID` against `NS_GET_MNTNS_ID`, and confirms fd-based statmount drops namespace id after unmount. The second path coordinates parent/child with pipes so the parent lists the child's mount namespace by namespace id and verifies each entry reports that same id.

## Dependencies
It depends on `NS_GET_MNTNS_ID`, `STATMOUNT_MNT_NS_ID`, `STATMOUNT_BY_FD`, `listmount`, `setup_userns()`, `wait_for_pid()`, procfs namespace paths, and kselftest helpers.

## Integration Points
It tests cross-namespace introspection used by other namespace-producing mount API tests.

## Risks
The helper `get_mnt_ns_id()` sleeps on open failure, which can slow failures. User namespace setup and external namespace listing depend on privileges and kernel feature support.

## Test/Build Signals
Passing output contains `test statmount ns id` and `test listmount ns id`, with skips when namespace id support is unavailable.
