# Research: sources/llvm-project/libc/test/src/unistd/rmdir_test.cpp

## Purpose
Validates the LLVM libc `rmdir` wrapper for successful directory removal and expected failure when the directory name does not exist.

## Important APIs/Data Structures
Primary libc calls under test or setup: `mkdir`, `rmdir`. Uses `ErrnoCheckingTest` plus errno matchers or assertions to validate success and failure paths.

## Control Flow
The tests create a directory via `mkdir`, remove it with `rmdir`, then separately assert `rmdir` on a missing name fails with `ENOENT`. The declared test cases are `CreateAndRemove`, `RemoveNonExistentDir`.

## Dependencies
`"src/sys/stat/mkdir.h"`, `"src/unistd/rmdir.h"`, `"test/UnitTest/ErrnoCheckingTest.h"`, `"test/UnitTest/ErrnoSetterMatcher.h"`, `"test/UnitTest/Test.h"`, `"hdr/fcntl_macros.h"`, `"hdr/sys_stat_macros.h"`. Additional local signals: uses `libc_make_test_file_path` for temporary test paths.

## Integration Points
Sits in the unistd unit-test layer and integrates the target wrapper with LLVM libc test helpers, errno checking, and host filesystem or process state where required.

## Risks
Filesystem tests can leave stale files or links if cleanup is skipped after a failing assertion. Negative paths mainly cover `ENOENT`; other platform-specific errno cases are not explored here.

## Test/Build Signals
Test signal is 2 LLVM libc unit-test cases: `LlvmLibcRmdirTest.CreateAndRemove`, `LlvmLibcRmdirTest.RemoveNonExistentDir`. Errno assertions are part of the pass/fail contract.
