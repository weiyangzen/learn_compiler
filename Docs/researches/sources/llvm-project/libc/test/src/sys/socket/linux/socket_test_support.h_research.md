# Research: sources/llvm-project/libc/test/src/sys/socket/linux/socket_test_support.h

## Purpose
Documents shared helper declarations used by tests around `strncpy, strnlen, socket`, with emphasis on matcher/helper contracts and how callers validate behavior.

## Important APIs/Data Structures
- Primary subject: `strncpy, strnlen, socket`.
- Fixtures/helpers/data structures: `struct sockaddr_un`, `struct SocketAddress`, `class SocketAddressMatcher`.

## Control Flow
Callers construct helper objects or invoke inline helper functions; the matcher stores the observed socket address, performs structural validation, and emits diagnostic text through `explainError` on mismatch.

## Dependencies
- Includes: `hdr/sys_socket_macros.h`, `hdr/types/size_t.h`, `hdr/types/socklen_t.h`, `hdr/types/struct_sockaddr_un.h`, `src/__support/CPP/string_view.h`, `src/__support/common.h`, `src/string/strncpy.h`, `src/string/strnlen.h`, `test/UnitTest/LibcTest.h`.

## Integration Points
- Integrated by the CMake test declarations in or above `sources/llvm-project/libc/test/src/sys/socket/linux`.
- Shares AF_UNIX address helpers/matchers across socket tests.

## Risks
- socket tests allocate kernel file descriptors and must close every descriptor on all paths to avoid test pollution.

## Test/Build Signals
- Build signal is primarily successful compilation and linkage into the relevant libc test suite.
