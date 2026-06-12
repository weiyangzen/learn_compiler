# Research: sources/llvm-project/libc/test/src/unistd/readlinkat_test.cpp

## Purpose
Validates the LLVM libc `readlinkat` wrapper by creating a symlink, reading its target relative to `AT_FDCWD`, and checking the `ENOENT` failure path for a missing link.

## Important APIs/Data Structures
Primary libc calls under test or setup: `symlink`, `readlinkat`, `unlink`. Uses `ErrnoCheckingTest` plus errno matchers or assertions to validate success and failure paths.

## Control Flow
The main path creates a symlink with `symlink`, calls `readlinkat(AT_FDCWD, link, buf, len)`, compares the returned slice with the target path, and removes the link with `unlink`. The declared test cases are `CreateAndUnlink`, `ReadlinkInNonExistentPath`.

## Dependencies
`"src/__support/CPP/string_view.h"`, `"src/string/string_utils.h"`, `"src/unistd/readlinkat.h"`, `"src/unistd/symlink.h"`, `"src/unistd/unlink.h"`, `"test/UnitTest/ErrnoCheckingTest.h"`, `"test/UnitTest/ErrnoSetterMatcher.h"`, `"test/UnitTest/Test.h"`, `"hdr/fcntl_macros.h"`. Additional local signals: uses `libc_make_test_file_path` for temporary test paths.

## Integration Points
Sits in the unistd unit-test layer and integrates the target wrapper with LLVM libc test helpers, errno checking, and host filesystem or process state where required.

## Risks
Filesystem tests can leave stale files or links if cleanup is skipped after a failing assertion. Directory-relative APIs depend on correct `AT_FDCWD` or directory descriptor handling. Negative paths mainly cover `ENOENT`; other platform-specific errno cases are not explored here.

## Test/Build Signals
Test signal is 2 LLVM libc unit-test cases: `LlvmLibcReadlinkatTest.CreateAndUnlink`, `LlvmLibcReadlinkatTest.ReadlinkInNonExistentPath`. Errno assertions are part of the pass/fail contract.
