# Research: sources/llvm-project/libc/test/src/fcntl/fcntl_test.cpp

## Purpose
Exercises fcntl descriptor duplication, file status flag access and mutation, advisory lock commands, use-after-close errors, and owner get/set behavior.

## Important APIs/Data Structures
Uses LIBC_NAMESPACE::fcntl/open/close/getpid, fcntl macros F_DUPFD, F_GETFL, F_SETFL, F_GETLK, F_SETLK, F_OFD_GETLK, F_OFD_SETLK, F_SETOWN, F_GETOWN, struct flock, and errno matchers.

## Control Flow
Individual TEST_F cases create build-tree test files, run the target fcntl command, assert errno success or EBADF, and close descriptors. LibcFcntlCommonLockTests templates common read/write lock and use-after-close checks across process-associated and open-file-description lock commands.

## Dependencies
Depends on fcntl/open/close/getpid implementations, hdr fcntl and stdio macros for SEEK_SET, struct_flock, errno, and ErrnoCheckingTest/ErrnoSetterMatcher.

## Integration Points
Registered by fcntl/CMakeLists.txt as fcntl_test in libc_fcntl_unittests. It validates several command families against libc's fcntl dispatch and OS file-lock behavior.

## Risks
Lock semantics and F_OFD_* availability can be platform-sensitive. The F_SETFL remove-append step uses bit manipulation that is narrowly tied to the tested flags, and all file tests depend on build-tree writable testdata paths.

## Test/Build Signals
Runtime signal is successful duplication, flag get/set, lock queries/sets, EBADF after close, and F_SETOWN/F_GETOWN round trip to getpid.
