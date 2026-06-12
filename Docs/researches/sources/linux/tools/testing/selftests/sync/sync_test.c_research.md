# Research: sources/linux/tools/testing/selftests/sync/sync_test.c

## Purpose
`sync_test.c` is the kselftest runner for the sync selftest suite. It checks runtime support, forks each test into an isolated child process, reports TAP-style kselftest results, and exits with pass/fail/skip status.

## Important APIs/Data Structures
The central helper is `run_test(int (*test)(void), char *name)`, used through `RUN_TEST()` from `synctest.h`. `sync_api_supported()` probes `/sys/kernel/debug/sync/sw_sync` with `stat()`. The `main()` function calls `ksft_print_header()`, `ksft_set_plan()`, `ksft_test_result_pass/fail()`, and final `ksft_exit_*()` helpers.

## Control Flow
Startup prints the kselftest header, verifies the sw_sync debugfs node, sets a plan of ten tests, and runs allocation, fence, wait, and stress tests in order. `run_test()` flushes stdout, forks, has the child `exit(test())`, and has the parent wait and convert child exit status into pass/fail output. After all tests, it checks `ksft_get_fail_cnt()` and exits pass only if no test failed.

## Dependencies
The runner depends on local `kselftest.h`, `synctest.h`, POSIX process APIs, debugfs visibility, and all test functions declared in `synctest.h`.

## Integration Points
This file binds together the entire sync directory. It is the binary invoked by the kselftest harness and is the only file that directly controls skip behavior for unsupported kernels or missing root/debugfs permissions.

## Risks
If a child is killed by signal rather than normal exit, `run_test()` returns failure without detailed signal reporting. The fixed plan must stay synchronized with the number of `RUN_TEST()` calls. Fork isolation helps cleanup but can hide fd leaks in individual tests.

## Test/Build Signals
Build success requires all declared test functions to link. Runtime skip messages distinguish unsupported kernel (`ENOENT`) from permission problems (`EACCES`). A final pass means all ten planned sync tests reported success.
