# Research: sources/llvm-project/libc/test/src/unistd/unlinkat_test.cpp

## Purpose
Validates `unlinkat` through both ordinary path resolution and directory-relative deletion, including the missing-file error path.

## Important APIs/Data Structures
Primary libc calls under test or setup: `open`, `openat`, `close`, `unlinkat`. Uses `ErrnoCheckingTest` plus errno matchers or assertions to validate success and failure paths.

## Control Flow
The success path creates a file with `open`, opens the current directory with `openat`, deletes relative to that descriptor using `unlinkat`, then closes the directory descriptor. The declared test cases are `CreateAndDeleteTest`, `UnlinkatNonExistentFile`.

## Dependencies
`"src/fcntl/open.h"`, `"src/fcntl/openat.h"`, `"src/unistd/close.h"`, `"src/unistd/unlinkat.h"`, `"test/UnitTest/ErrnoCheckingTest.h"`, `"test/UnitTest/ErrnoSetterMatcher.h"`, `"test/UnitTest/Test.h"`, `<sys/stat.h>`. Additional local signals: uses `libc_make_test_file_path` for temporary test paths.

## Integration Points
Sits in the unistd unit-test layer and integrates the target wrapper with LLVM libc test helpers, errno checking, and host filesystem or process state where required.

## Risks
Filesystem tests can leave stale files or links if cleanup is skipped after a failing assertion. Directory-relative APIs depend on correct `AT_FDCWD` or directory descriptor handling. Negative paths mainly cover `ENOENT`; other platform-specific errno cases are not explored here.

## Test/Build Signals
Test signal is 2 LLVM libc unit-test cases: `LlvmLibcUnlinkatTest.CreateAndDeleteTest`, `LlvmLibcUnlinkatTest.UnlinkatNonExistentFile`. Errno assertions are part of the pass/fail contract.
