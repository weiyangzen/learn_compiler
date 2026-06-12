# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_interceptors_netbsd_compat.inc

## Purpose
This NetBSD-only include adds interceptors for older, versioned VFS entry points such as `__statvfs90` and `__getmntinfo13`. It exists because NetBSD keeps legacy ABI symbols alive and sanitizer coverage would be incomplete if it only wrapped the newest names.

## Important APIs/Data Structures
The file defines interceptors for `statvfs`, `fstatvfs`, `__getmntinfo13`, `getvfsstat`, `statvfs1`, and `fstatvfs1`, then redefines `INIT_STATVFS`, `INIT_GETMNTINFO`, `INIT_GETVFSSTAT`, and `INIT_STATVFS1` so the includer registers both the public and versioned symbols. It also depends on ABI-size constants such as `struct_statvfs90_sz`.

## Control Flow
The file first undefines the public names to avoid preprocessor conflicts with the versioned forms. Each interceptor enters the common interceptor context, marks incoming pathname or descriptor state as readable, calls the real function, and on success marks the returned structure or array region as written. File-descriptor variants also perform descriptor access/acquire bookkeeping.

## Dependencies
This code is active only under `SANITIZER_NETBSD` and expects the common interceptor framework to provide `REAL(...)`, `COMMON_INTERCEPTOR_READ_RANGE`, `COMMON_INTERCEPTOR_WRITE_RANGE`, `COMMON_INTERCEPTOR_FD_ACCESS`, and `COMMON_INTERCEPTOR_FD_ACQUIRE`.

## Integration Points
It plugs into the broader POSIX interceptor set and overrides the normal `INIT_*` macros so the NetBSD build registers both legacy and current VFS entry points from one place.

## Risks
The file carries explicit `FIXME` notes about AddressSanitizer: the real VFS call can write through a stale pointer and corrupt freed-memory metadata. It is also tightly tied to the `90`-series structure layout constants, so an ABI revision would require the wrapper sizes to move in lockstep.

## Test/Build Signals
Its strongest build signal is platform gating: the entire include compiles only on NetBSD and the redefined `INIT_*` macros must be picked up by the surrounding interceptor source. Runtime success is indicated by successful registration of both public and versioned symbols rather than by any local self-test.
