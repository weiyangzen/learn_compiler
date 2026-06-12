# Research: sources/llvm-project/libc/test/src/unistd/syscall_test.cpp

## Purpose
Smoke-tests the variadic `syscall` macro and internal syscall dispatch over several argument counts by invoking process, symlink, readlink, open, pwrite, fsync, close, and linkat operations.

## Important APIs/Data Structures
Primary libc calls under test or setup: `syscall`. Uses `ErrnoCheckingTest` plus errno matchers or assertions to validate success and failure paths.

## Control Flow
The tests call the `LIBC_NAMESPACE::syscall` macro with one argument for `SYS_gettid`, then with multi-argument filesystem syscalls selected through `#ifdef` fallbacks for syscall availability. The declared test cases are `TrivialCall`, `SymlinkCreateDestroy`, `FileReadWrite`, `FileLinkCreateDestroy`.

## Dependencies
`"src/unistd/syscall.h"`, `"test/UnitTest/ErrnoCheckingTest.h"`, `"test/UnitTest/ErrnoSetterMatcher.h"`, `"test/UnitTest/Test.h"`, `"hdr/fcntl_macros.h"`, `<sys/stat.h>    // For S_* flags.`, `<sys/syscall.h> // For syscall numbers.`, `<unistd.h>`. Additional local signals: uses files under the relative `testdata` directory.

## Integration Points
Sits in the unistd unit-test layer and integrates the target wrapper with LLVM libc test helpers, errno checking, and host filesystem or process state where required.

## Risks
Results depend on platform syscall number availability and filesystem permissions in `testdata`; the preprocessor fallback paths are part of the portability surface.

## Test/Build Signals
Test signal is 4 LLVM libc unit-test cases: `LlvmLibcSyscallTest.TrivialCall`, `LlvmLibcSyscallTest.SymlinkCreateDestroy`, `LlvmLibcSyscallTest.FileReadWrite`, `LlvmLibcSyscallTest.FileLinkCreateDestroy`. Errno assertions are part of the pass/fail contract.
