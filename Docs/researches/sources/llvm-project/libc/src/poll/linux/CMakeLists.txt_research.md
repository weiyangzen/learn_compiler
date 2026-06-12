# Research: sources/llvm-project/libc/src/poll/linux/CMakeLists.txt

## Purpose
This CMake file registers the Linux implementation object for `poll`. It is the target-specific build manifest that turns `poll.cpp` into the `.linux.poll` entrypoint consumed by the parent OS-dispatch CMake file, with the headers and support libraries needed for direct syscall-based implementation.

## Important APIs/Data Structures
Entrypoints registered: `poll`. The important build API is `add_entrypoint_object(poll ...)` with `SRCS poll.cpp`, `HDRS ../poll.h`, and dependencies on `libc.hdr.types.nfds_t`, `libc.hdr.types.struct_pollfd`, `libc.hdr.types.struct_timespec`, `libc.include.sys_syscall`, `libc.src.__support.OSUtil.osutil`, and `libc.src.errno.errno`. These dependencies correspond to the runtime API types `nfds_t`, `pollfd`, and `timespec`, plus syscall numbers, syscall invocation support, and errno storage.

## Control Flow
The file has declarative CMake control flow only. During configuration, CMake creates a Linux `poll` entrypoint target, associates it with `poll.cpp`, makes the parent `poll.h` declaration visible, and ensures the syscall/type/errno support targets are built before this entrypoint. Runtime branching such as `SYS_poll` versus `SYS_ppoll` fallback lives in `poll.cpp`, not in this CMake file.

## Dependencies
Build dependencies mentioned: `libc.hdr.types.nfds_t`, `libc.hdr.types.struct_pollfd`, `libc.hdr.types.struct_timespec`, `libc.include.sys_syscall`, `libc.src.__support.OSUtil.osutil`, `libc.src.errno.errno`. The type dependencies provide LLVM libc's internal header wrappers for the POSIX API, `sys_syscall` exposes syscall numbers, `OSUtil.osutil` provides `syscall_impl`, and errno support is required because negative kernel returns are translated into `libc_errno`.

## Integration Points
It is consumed by the parent `poll/CMakeLists.txt` OS alias when `LIBC_TARGET_OS` resolves to Linux. It also binds the source-level implementation `sources/llvm-project/libc/src/poll/linux/poll.cpp` to the public implementation header `sources/llvm-project/libc/src/poll/poll.h`, giving the generic entrypoint graph a concrete Linux backend.

## Risks
Missing syscall or type dependencies will surface as target-specific build failures. A more subtle risk is dependency under-declaration: `poll.cpp` uses both syscall metadata and libc errno behavior, so removing either dependency could pass some configuration paths but fail during compilation or link. The target also assumes Linux syscall availability is handled in source by `SYS_poll`, `SYS_ppoll`, or `SYS_ppoll_time64` branches.

## Test/Build Signals
Build signal is Linux CMake target generation and compilation of the `poll` entrypoint. Runtime tests should cover syscall return and errno translation, zero and negative timeouts, invalid descriptors, and fallback behavior on platforms where direct `SYS_poll` is not available but `ppoll` or `ppoll_time64` is.
