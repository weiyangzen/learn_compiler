# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan_interceptors_posix.cpp

## Purpose
Implements POSIX RTSan interceptors for realtime-unsafe library and syscall wrapper APIs, registering each interceptor and forwarding calls to the real implementation after notifying RTSan.

## Important APIs/Data Structures
Defines many `INTERCEPTOR` wrappers and `__rtsan::InitializeInterceptors()`. Key support includes `DlsymAlloc` for allocations before RTSan initialization, sanitizer `INTERCEPT_FUNCTION`/`REAL` macros, `OpenReadsVaArgs`, platform feature macros from `sanitizer_platform_interceptors.h`, and optional `RTSAN_MAYBE_INTERCEPT_*` macros.

## Control Flow
Each wrapper calls `__rtsan_notify_intercepted_call("name")` unless special early-allocation or null-free cases apply, then invokes `REAL(name)` with correctly forwarded arguments. Varargs functions such as `open`, `fcntl`, `ioctl`, `mremap`, and `syscall` manually read optional arguments. `InitializeInterceptors` registers memory, filesystem, stream, concurrency, sleeping, socket, I/O multiplexing, Linux/Darwin-specific, process, and syscall families, using conditional macros for platform availability and symbol-version handling for older glibc pthread condition variables.

## Dependencies
Depends on POSIX sanitizer platform support, interception infrastructure, allocator-dlsym support, glibc version helpers, RTSan public notification APIs, and many system headers for file, socket, pthread, poll/select, mmap, and time types.

## Integration Points
Called by `__rtsan_init` before normal checking begins. Interceptors are the primary way RTSan detects unsafe library calls in realtime contexts. The listed RTSan interceptor tests exercise most wrappers by expecting death in realtime and survival outside realtime.

## Risks
Varargs forwarding is architecture-sensitive and explicitly assumes current supported ABIs tolerate reading maximal argument slots. Missing platform guards can cause link failures for unavailable functions. `DlsymAlloc` must avoid recursion during early dynamic symbol resolution. Treating broad API families as unsafe may produce intentional false positives for some nonblocking use cases, as noted for `O_NONBLOCK`.

## Test/Build Signals
`rtsan_test_interceptors_posix.cpp` is the main signal and covers allocation, mmap, file, stream, pthread, socket, poll/epoll/kqueue, pipe, syscall, and platform-specific wrappers. POSIX RTSan builds must also pass sanitizer_common interceptor verification where enabled.

