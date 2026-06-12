# Research: sources/llvm-project/libc/src/poll/poll.h

## Purpose
This header declares LLVM libc's `poll` entry point. It gives the implementation and CMake alias a shared prototype for the Linux syscall-backed function.

## Important APIs/Data Structures
Primary declaration(s): `int poll(pollfd *fds, nfds_t nfds, int timeout)`. Important API types are `pollfd`, `nfds_t`, and the millisecond timeout integer.

## Control Flow
There is no runtime flow in the header; compile-time flow is the include guard and namespace declaration.

## Dependencies
Direct includes: `hdr/types/nfds_t.h`, `hdr/types/struct_pollfd.h`, `src/__support/macros/config.h`.

## Integration Points
`poll/linux/poll.cpp` includes this header, while `poll/CMakeLists.txt` exposes an OS-specific alias to the target implementation.

## Risks
The prototype must stay aligned with system poll ABI types and the generated public headers.

## Test/Build Signals
Build signal is successful compilation of any entrypoint object that includes this header. Test signal should come from the corresponding function tests because this file itself contains declarations only.

