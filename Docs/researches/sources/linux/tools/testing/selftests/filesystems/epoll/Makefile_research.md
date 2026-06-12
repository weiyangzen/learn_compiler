# Research: sources/linux/tools/testing/selftests/filesystems/epoll/Makefile

## Purpose
Build metadata for epoll filesystem selftests.

## Important APIs/Data Structures
Adds kernel header includes, links with `-lpthread`, sets `TEST_GEN_PROGS := epoll_wakeup_test`, and includes `../../lib.mk`.

## Control Flow
Kselftest compiles the epoll wakeup test binary from the directory's source file.

## Dependencies
Requires pthreads, kernel headers, compiler, and kselftest infrastructure.

## Integration Points
Registers the epoll wakeup test under filesystem selftests.

## Risks
This Makefile alone does not describe runtime behavior; pthread linkage implies concurrency-sensitive runtime tests in the associated source.

## Test/Build Signals
Successful build produces `epoll_wakeup_test`; runtime pass/fail is provided by that binary.
