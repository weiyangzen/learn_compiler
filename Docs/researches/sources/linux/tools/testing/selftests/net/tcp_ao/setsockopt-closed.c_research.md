# Research: sources/linux/tools/testing/selftests/net/tcp_ao/setsockopt-closed.c

## Purpose
This file is a broad TCP-AO socket option ABI validation test on closed or not-yet-connected sockets. It checks minimum and extended optlen handling, invalid field combinations, duplicate key detection, optmem key limits, AO info setting/getting, and key filtering behavior.

## Important APIs/Data Structures
- `prepare_defs()` creates a socket and prepares default `tcp_ao_add`, `tcp_ao_del`, `tcp_ao_info_opt`, or `tcp_ao_getsockopt` arguments.
- `__setsockopt_checked()`, `setsockopt_checked()`, and `getsockopt_checked()` run an operation, compare expected errno, close the socket, and verify successful AO state where appropriate.
- `extend_tests()` checks undersized, oversized, null optval, and null optlen behavior.
- `test_einval_add_key()`, `test_einval_del_key()`, `test_einval_ao_info()`, and `test_einval_get_keys()` cover invalid AO UAPI combinations.
- `duplicate_tests()` checks overlapping and duplicate master key tuple detection.
- `prepare_test_keys()`, `fetch_all_keys()`, `compare_mkts()`, and `filter_tests()` validate `TCP_AO_GET_KEYS` filters.
- `FILTER_TEST_NKEYS` fixes the key set size for filter coverage.

## Control Flow
The client-only test first converts an MD5 peer address used for the AO-required-with-MD5 case. It then runs extension tests for each AO sockopt command, invalid-argument tests, filter tests, and duplicate tests. Most cases create a fresh socket, prepare a baseline key or info object, mutate one field into an interesting state, run the sockopt, and assert the exact expected result.

Filter tests create 16 keys with unique passwords, randomized insertion order, one current key, one rnext key, and one same-ID/different-address key. They then fetch all keys and verify filtering by full tuple, current, rnext, ID pair, and `nkeys` truncation reporting.

## Dependencies
The file depends on TCP-AO UAPI structs and constants, optional TCP-MD5 support, `aolib.h` key preparation helpers, socket key verification helpers, optmem helpers from `lib/setup.c`, and kernel support for `TCP_AO_ADD_KEY`, `TCP_AO_DEL_KEY`, `TCP_AO_INFO`, and `TCP_AO_GET_KEYS`.

## Integration Points
This test is the primary ABI regression guard for TCP-AO sockopt validation. It integrates with the MD5 code path for conflict checks, with the generic AO key comparison helper in `lib/sock.c`, and with optmem sysctl manipulation to exercise kernel memory accounting limits.

## Risks
The exact errno contract is part of what this test asserts, so kernel-side validation order changes can break it even if user-visible behavior is arguably equivalent. The optmem limit test depends on an approximate kernel `struct tcp_ao_key` size constant and should not run concurrently with other optmem-changing tests. Random key insertion order means filter comparison must remain order-insensitive.

## Test/Build Signals
`main()` registers 126 kselftest results. Passing output includes expected `EINVAL`, `EFAULT`, `ENOENT`, `EEXIST`, `EKEYREJECTED`, and `EMSGSIZE` cases, successful state readback after valid AO operations, correct key filter matches, and an optmem limit hit after a plausible number of keys.
