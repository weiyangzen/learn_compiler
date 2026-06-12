# Research: sources/linux/include/asm-generic/compat.h

## Purpose
Defines generic compat ABI scalar types and compatibility helper aliases for 32-bit user ABI support on 64-bit kernels.

## Important APIs/Data Structures
- Macros and aliases: `COMPAT_USER_HZ`, `COMPAT_RLIM_INFINITY`, `COMPAT_OFF_T_MAX`, `compat_arg_u64(name)`, `compat_arg_u64_dual(name)`, `compat_arg_u64(name)`, `compat_arg_u64_dual(name)`, `compat_arg_u64_glue(name)`, `_COMPAT_NSIG`, `_COMPAT_NSIG_BPW`.
- Data declarations: struct `compat_statfs`, struct `compat_ipc64_perm`, struct `compat_semid64_ds`, struct `compat_ipc64_perm`, struct `compat_msqid64_ds`, struct `compat_ipc64_perm`, struct `compat_shmid64_ds`, struct `compat_ipc64_perm`, 33 typedef declaration(s).

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation. Configuration branches visible here include `CONFIG_COMPAT_FOR_U64_ALIGNMENT`, `CONFIG_CPU_BIG_ENDIAN`. Architecture-provided symbols can short-circuit defaults through guards such as `COMPAT_OFF_T_MAX`, `COMPAT_RLIM_INFINITY`, `COMPAT_USER_HZ`, `CONFIG_CPU_BIG_ENDIAN`, `_COMPAT_NSIG`, `compat_arg_u64`, `compat_dev_t`, `compat_fsid_t`.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: `CONFIG_COMPAT_FOR_U64_ALIGNMENT`, `CONFIG_CPU_BIG_ENDIAN`.

## Integration Points
It participates in ABI-facing entry or user-memory paths, so type sizes and fault handling are part of the contract. Integration is mainly through macro aliases consumed by generic kernel headers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- ABI and user-access helpers must preserve type width, sign extension, and fault-return behavior for both native and compat tasks.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_COMPAT_FOR_U64_ALIGNMENT`, `CONFIG_CPU_BIG_ENDIAN`.
- Syscall ABI selftests, seccomp tests, and compat build coverage are important because most behavior is observed at process-entry boundaries.
