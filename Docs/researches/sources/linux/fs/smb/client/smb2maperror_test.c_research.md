# Research: sources/linux/fs/smb/client/smb2maperror_test.c

## Purpose
This file defines a KUnit suite for SMB2 NTSTATUS-to-POSIX error mapping. It verifies that each entry in the production mapping table can be found by the binary-search lookup helper and that the returned entry matches the expected status, errno, and status string.

## Important APIs and Data Structures
`test_cmp_map()` accepts an expected `struct status_to_posix_error`, calls `smb2_get_err_map_test()`, asserts that a result exists, and compares `smb2_status`, `posix_error`, and `status_string`.

`maperror_test_check_search()` iterates from zero to `smb2_error_map_num - 1` and checks every entry exposed through `smb2_error_map_table_test`.

`maperror_test_cases[]` contains the single KUnit case, and `maperror_suite` registers it under the suite name `smb2_maperror`.

## Control Flow
When the KUnit suite runs, the single test walks the entire exported mapping table. Each table row is used as a search key against the same production lookup routine used by the mapper. A missing result aborts the current assertion path, while mismatched fields are reported as expectation failures.

## Dependencies
The test depends on KUnit, CIFS global declarations, `struct status_to_posix_error` from `smb2glob.h`, and test-only symbols declared through `smb2proto.h` and exported by `smb2maperror.c` when `CONFIG_SMB_KUNIT_TESTS` is enabled.

## Integration Points
This test is tightly coupled to `smb2maperror.c`. It validates the compatibility between the generated mapping table ordering/content and `smb2_get_err_map()` binary search behavior. The module metadata identifies it as GPL and describes it as SMB2 maperror KUnit coverage.

## Risks
The test confirms all present entries are searchable, but it does not independently verify that every important NTSTATUS exists in the table or that each POSIX errno is semantically correct. Because expected values come from the same table being searched, the test mainly catches sorting/search regressions rather than bad mapping policy.

If the test-only exports are not enabled or symbol visibility changes, the suite will fail to build or link. String comparisons assume status string pointers refer to stable null-terminated strings.

## Test and Build Signals
Build signals require `CONFIG_SMB_KUNIT_TESTS` and KUnit support, plus the corresponding test exports in `smb2maperror.c`. Runtime success is the KUnit suite `smb2_maperror` passing its `maperror_test_check_search` case over all `smb2_error_map_num` entries.

Useful additional tests would exercise `map_smb2_to_linux_error()` directly for success, known mapped errors, unknown fallback, and logging-suppressed statuses.
