# Research: sources/llvm-project/libc/src/sys/epoll/epoll_pwait2.h

## Purpose
Declares the libc `epoll_pwait2` entrypoint or helper interface for use by implementation and build glue.

## Important APIs/Data Structures
- Visible declarations include: `int epoll_pwait2(int epfd, epoll_event *events, int maxevents, const timespec *timeout, const sigset_t *sigmask);`.
- Include guard: `LLVM_LIBC_SRC_SYS_EPOLL_EPOLL_PWAIT2_H`.

## Control Flow
- This header has no runtime control flow; it exposes declarations, include guards, and the namespace boundary consumed by implementation files and generated entrypoint objects.

## Dependencies
- local/support headers: `hdr/types/sigset_t.h`, `hdr/types/struct_epoll_event.h`, `hdr/types/struct_timespec.h`, `src/__support/macros/config.h`.

## Integration Points
- Included by implementation files in this subset to share declarations or small helpers while preserving LLVM libc namespace isolation.

## Risks
- The main risk is interface drift between declarations and the implementation files that include this header.

## Test/Build Signals
- Build signal is successful compilation of every implementation that includes this header.

## Source Facts
- source lines: 25; direct includes: 4.
