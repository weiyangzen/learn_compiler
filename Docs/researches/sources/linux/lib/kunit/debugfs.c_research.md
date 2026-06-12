# Research: sources/linux/lib/kunit/debugfs.c

## Purpose
This file implements KUnit's debugfs representation. It creates per-suite result files containing the latest KTAP log and optional run files that trigger suite re-execution.

## Important APIs and Data Structures
- `kunit_debugfs_init()` creates the root `kunit` debugfs directory.
- `kunit_debugfs_cleanup()` removes the root recursively.
- `kunit_debugfs_create_suite()` allocates suite/test logs and creates per-suite debugfs files.
- `kunit_debugfs_destroy_suite()` removes files and destroys logs.
- `debugfs_results_fops` backs read-only `results`; `debugfs_run_fops` backs writable `run`.
- `suite->log`, `test_case->log`, and `suite->debugfs` store integration state.

## Control Flow
Suite creation first allocates string streams for the suite and each test case, enabling append-newline behavior. It then creates `/sys/kernel/debug/kunit/<suite>/results` and, for non-init suites, `/run`. Reading results emits a KTAP wrapper, each test log, the suite log, and a final suite status line. Writing any content to `run` calls `__kunit_test_suites_init()` for that one suite and returns the write count.

## Dependencies
The file depends on debugfs, seq_file operations, KUnit test APIs, test-bug support, and the internal `string-stream` implementation.

## Integration Points
The public declarations are in `debugfs.h`, and the implementation is included only under `CONFIG_KUNIT_DEBUGFS`. KUnit suite registration paths call create/destroy helpers so test logs persist after execution and can be read by userspace tooling.

## Risks
If log allocation fails midway, creation unwinds streams and does not create debugfs files. The `run` file ignores written contents, so it is only a trigger. Init suites do not get run files because rerunning init-only code is unsafe. Result output depends on logs being retained and not concurrently destroyed while read.

## Test/Build Signals
Build inclusion requires `CONFIG_KUNIT_DEBUGFS=y`. Runtime signals are the presence of `/sys/kernel/debug/kunit/<suite>/results`, valid KTAP content, and successful suite reruns by writing to non-init suite `run` files.
