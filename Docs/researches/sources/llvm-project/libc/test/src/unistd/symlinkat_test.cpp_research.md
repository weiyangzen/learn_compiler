# Research: sources/llvm-project/libc/test/src/unistd/symlinkat_test.cpp

## Purpose
Validates `symlinkat` with directory-relative creation, successful open-through of the created link, cleanup, and failure for a nonexistent path.

## Important APIs/Data Structures
Primary libc calls under test or setup: `open`, `close`, `symlinkat`, `unlink`. Uses `ErrnoCheckingTest` plus errno matchers or assertions to validate success and failure paths.

## Control Flow
The success path opens the current directory, creates a symlink relative to that descriptor with `symlinkat`, opens the resulting link, closes descriptors, and unlinks the path. The declared test cases are `CreateAndUnlink`, `SymlinkInNonExistentPath`.

## Dependencies
`"src/fcntl/open.h"`, `"src/unistd/close.h"`, `"src/unistd/symlinkat.h"`, `"src/unistd/unlink.h"`, `"test/UnitTest/ErrnoCheckingTest.h"`, `"test/UnitTest/ErrnoSetterMatcher.h"`, `"test/UnitTest/Test.h"`, `<sys/stat.h>`. Additional local signals: uses `libc_make_test_file_path` for temporary test paths; uses files under the relative `testdata` directory.

## Integration Points
Sits in the unistd unit-test layer and integrates the target wrapper with LLVM libc test helpers, errno checking, and host filesystem or process state where required.

## Risks
Filesystem tests can leave stale files or links if cleanup is skipped after a failing assertion. Directory-relative APIs depend on correct `AT_FDCWD` or directory descriptor handling. Negative paths mainly cover `ENOENT`; other platform-specific errno cases are not explored here.

## Test/Build Signals
Test signal is 2 LLVM libc unit-test cases: `LlvmLibcSymlinkatTest.CreateAndUnlink`, `LlvmLibcSymlinkatTest.SymlinkInNonExistentPath`. Errno assertions are part of the pass/fail contract.
