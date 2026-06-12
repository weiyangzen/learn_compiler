# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_interceptors_netbsd_compat.inc

## Purpose
This NetBSD-only include file adds compatibility interceptors for old versioned VFS functions supported by NetBSD 9.0 and current 9.99.26-era symbol names.

## Important APIs/data structures
The file defines interceptors for `statvfs`, `fstatvfs`, `__getmntinfo13`, `getvfsstat`, `statvfs1`, and `fstatvfs1`. It rewrites initialization macros `INIT_STATVFS`, `INIT_GETMNTINFO`, `INIT_GETVFSSTAT`, and `INIT_STATVFS1` to register both public and versioned NetBSD symbols. The primary size constant is `struct_statvfs90_sz`.

## Control flow
The file first undefines symbol aliases to avoid preprocessor conflicts. Each interceptor enters the common interceptor framework, marks string paths or file descriptors as read/accessed, calls the real function, and marks output structures as written on success. File-descriptor variants also acquire the descriptor after successful metadata calls.

## Dependencies
It is compiled only under `SANITIZER_NETBSD`. It depends on the common interceptor macro set, `REAL`, `COMMON_INTERCEPT_FUNCTION`, `COMMON_INTERCEPTOR_FD_ACCESS`, `COMMON_INTERCEPTOR_FD_ACQUIRE`, `internal_strlen`, and NetBSD platform layout constants.

## Integration points
The main common interceptor source includes this compatibility layer when building NetBSD sanitizer runtimes. Its macro redefinitions plug into the normal common-interceptor initialization sequence.

## Risks
The comments note an ASan risk where the real syscall may write into freed memory before sanitizer metadata can react. ABI-size drift in NetBSD versioned structs would make `struct_statvfs90_sz` annotations wrong. The file is narrow to older symbol versions, so missing future compatibility names would reduce coverage.

## Test/build signals
Build signals are NetBSD sanitizer runtime builds with versioned libc symbols available. Runtime tests should exercise `statvfs`, `fstatvfs`, mount-table enumeration, and successful descriptor acquisition paths on NetBSD.
