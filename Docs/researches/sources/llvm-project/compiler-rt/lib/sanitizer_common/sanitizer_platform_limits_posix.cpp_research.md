# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_platform_limits_posix.cpp

## Purpose
Materializes the POSIX platform-limit declarations for Linux, Apple, Haiku, and AIX. It includes real system headers, exports `sizeof` values and libc/kernel constants, and performs compile-time checks that sanitizer mirror structs in `sanitizer_platform_limits_posix.h` match the platform ABI.

## Important APIs/Data Structures
- Exported size constants include common libc structures (`utsname`, `stat`, `rusage`, `siginfo_t`, `pthread_*`, `timeval`, `regex_t`), filesystem/network structures, Linux kernel structures, SysV IPC structures, ioctl payload structures, and ptrace register structures.
- `ucontext_t_sz(void *ctx)` returns `sizeof(ucontext_t)` except on glibc x86-64, where it detects extended xstate data in the signal frame and accounts for the dynamic FP state area.
- `__user_cap_data_struct_sz(void *hdrp)` varies capability data size by header version.
- `__sanitizer_in_addr_sz(int af)` maps `AF_INET` and `AF_INET6` to address object sizes.
- Exported constants include signal handler sentinel addresses, `SA_SIGINFO`, address families, `PATH_MAX`, `MAP_FIXED`, `GLOB_*`, `WRDE_DOOFFS`, ptrace requests, SysV shared-memory commands, ioctl request numbers, and `SEGV_*` codes.
- Layout validation uses `COMPILER_CHECK`, `CHECK_TYPE_SIZE`, `CHECK_SIZE_AND_OFFSET`, and `CHECK_STRUCT_SIZE_AND_OFFSET`.

## Control Flow
At compile time, the file first undefines `_FILE_OFFSET_BITS` and `_TIME_BITS` on Linux/Apple so tests see the libc ABI used by exported functions, not a user-facing remapped ABI. Preprocessor branches include only headers and constants available for the target OS/libc. Runtime logic is limited to small helper functions such as `ucontext_t_sz`, `__user_cap_data_struct_sz`, and `__sanitizer_in_addr_sz`; the rest is static initialization of exported variables. After definitions, the file runs a long sequence of compile-time layout checks against real platform types.

## Dependencies
- Depends on `sanitizer_platform.h`, `sanitizer_glibc_version.h`, `sanitizer_common.h`, `sanitizer_internal_defs.h`, `sanitizer_platform_interceptors.h`, and `sanitizer_platform_limits_posix.h`.
- Pulls many system headers, including libc, networking, signal, pthread, filesystem, Linux kernel, ptrace, ioctl, glob, XDR, mqueue, and AIX-specific headers.
- Relies on platform macros such as `SANITIZER_LINUX`, `SANITIZER_ANDROID`, `SANITIZER_GLIBC`, `SANITIZER_APPLE`, `SANITIZER_HAIKU`, `SANITIZER_AIX`, architecture defines, and glibc version checks.

## Integration Points
This implementation backs sanitizer interceptors that need exact platform sizes and constants when validating user memory, copying structures, or decoding ioctl/ptrace requests. It must stay consistent with `sanitizer_platform_limits_posix.h`; a mismatch breaks compile-time checks or causes runtime interceptors to read the wrong fields. Signal code uses the exported signal constants, filesystem/socket interceptors use struct sizes, and ioctl logic relies on the request-number table.

## Risks
- ABI drift is the main risk: a new libc/kernel header may change structure definitions, field offsets, or available constants.
- The `_FILE_OFFSET_BITS` and `_TIME_BITS` undefines are deliberate; removing them can make checks validate the wrong ABI.
- Some checks are conditional because libc variants disagree with POSIX, especially `msghdr`/`cmsghdr`, `ipc_perm`, and older s390x/sparc signal layouts.
- The x86-64 `ucontext_t_sz` path manually inspects FP-state memory layout and depends on kernel/glibc signal-frame conventions.

## Test/Build Signals
The strongest signal is a successful compiler-rt sanitizer build on each supported POSIX platform/libc/architecture, because most failures surface as `COMPILER_CHECK` errors. Runtime tests should cover interceptors for signals, sockets, directory entries, glob/wordexp, ioctl, ptrace, SysV IPC, and capability APIs. Linux builds against glibc, musl, Android, and non-x86 architectures are especially valuable.
