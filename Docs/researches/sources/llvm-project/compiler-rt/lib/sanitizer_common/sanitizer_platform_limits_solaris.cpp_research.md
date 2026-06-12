# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_platform_limits_solaris.cpp

## Purpose
Defines Solaris-specific platform-limit exports and validates sanitizer mirror types against real Solaris system headers. It is the implementation companion to `sanitizer_platform_limits_solaris.h`.

## Important APIs/Data Structures
- Exports size constants for Solaris libc structures including `utsname`, `stat`, `stat64`, `rusage`, `tm`, `passwd`, `group`, `siginfo_t`, `sigaction`, `stack_t`, `itimerval`, pthread types, `timeval`, `mbstate_t`, `sigset_t`, `statfs`, `sockaddr`, `timespec`, `statvfs`, and `statvfs64` on 32-bit Solaris.
- Exports signal constants `sig_ign`, `sig_dfl`, `sig_err`, `sa_siginfo`, and `si_SEGV_MAPERR`/`si_SEGV_ACCERR`.
- Exports Solaris constants for `IPC_STAT`, `MAP_FIXED`, address families, glob/wordexp, `PATH_MAX`, and selected file/socket/terminal/tape ioctl requests.
- Implements `ucontext_t_sz(void *ctx)` and `__sanitizer_in_addr_sz(int af)`.
- Performs layout checks for `pthread_attr_t`, `socklen_t`, `dl_phdr_info`, `glob_t`, `addrinfo`, `hostent`, `iovec`, `msghdr`, `cmsghdr`, `dirent`, `dirent64`, `ifconf`, `pollfd`, `sigset_t`, `sigaction`, `wordexp_t`, `tm`, `ether_addr`, SysV IPC, `ifaddrs`, `timeb`, passwd/group, XDR, and `sem_t`.

## Control Flow
Runtime control flow is minimal. Most variables are initialized directly from `sizeof` or system constants. `__sanitizer_in_addr_sz` switches on `AF_INET` and `AF_INET6`, returning zero for unknown families. The rest of the file is compile-time checking after `using namespace __sanitizer`.

## Dependencies
- Gated by `SANITIZER_SOLARIS`.
- Includes Solaris libc, networking, RPC/XDR, semaphore, signal, filesystem, terminal, route, shared-memory, statvfs, time, utmp, and wordexp headers.
- Includes `sanitizer_internal_defs.h` and `sanitizer_platform_limits_solaris.h` after system headers to avoid macro/name clashes.

## Integration Points
Solaris interceptors use the exported sizes and constants to validate user buffers for libc calls and ioctls. Signal handling consumes the signal constants and sigaction layout. Socket and resolver interceptors use address and network struct mirrors. Build-time checks enforce consistency with `sanitizer_platform_limits_solaris.h` before these values can be linked into sanitizer runtimes.

## Risks
- Solaris 32-bit and 64-bit layouts differ, notably `statvfs64`, `dirent`, shared-memory fields, and signal action padding.
- The selected ioctl list is smaller than NetBSD/Linux; unsupported requests may need explicit `IOCTL_NOT_PRESENT` handling elsewhere.
- XDR and network structures depend on system header availability and exact Solaris field ordering.
- Duplicate or stale size exports can compile but cause interceptor misvalidation if layout checks do not cover a newly used field.

## Test/Build Signals
Successful Solaris compiler-rt builds are the key signal because the file is dominated by `COMPILER_CHECK` layout assertions. Runtime coverage should include signal setup, resolver/socket calls, glob/wordexp, passwd/group lookup, SysV shared memory, XDR interceptors, stat/statvfs, and ioctl paths for the exported requests.
