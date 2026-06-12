# Research: sources/llvm-project/libc/test/src/unistd/symlink_test.cpp

## Purpose
Validates `symlink` creation against a test path, opens the created link to prove it resolves, removes it, and checks failure for a nonexistent parent path.

## Important APIs/Data Structures
Primary libc calls under test or setup: `open`, `close`, `symlink`, `unlink`. Uses `ErrnoCheckingTest` plus errno matchers or assertions to validate success and failure paths.

## Control Flow
The success path creates a symlink, opens the link path to confirm it can be resolved, closes the descriptor, and unlinks the symlink. The declared test cases are `CreateAndUnlink`, `SymlinkInNonExistentPath`.

## Dependencies
`"src/fcntl/open.h"`, `"src/unistd/close.h"`, `"src/unistd/symlink.h"`, `"src/unistd/unlink.h"`, `"test/UnitTest/ErrnoCheckingTest.h"`, `"test/UnitTest/ErrnoSetterMatcher.h"`, `"test/UnitTest/Test.h"`, `<sys/stat.h>`. Additional local signals: uses `libc_make_test_file_path` for temporary test paths.

## Integration Points
Sits in the unistd unit-test layer and integrates the target wrapper with LLVM libc test helpers, errno checking, and host filesystem or process state where required.

## Risks
Filesystem tests can leave stale files or links if cleanup is skipped after a failing assertion. Negative paths mainly cover `ENOENT`; other platform-specific errno cases are not explored here.

## Test/Build Signals
Test signal is 2 LLVM libc unit-test cases: `LlvmLibcSymlinkTest.CreateAndUnlink`, `LlvmLibcSymlinkTest.SymlinkInNonExistentPath`. Errno assertions are part of the pass/fail contract.
