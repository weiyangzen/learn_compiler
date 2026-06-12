# Research: sources/linux/include/asm-generic/syscall.h

## Purpose
Provides generic syscall argument, number, return-value, rollback, and error helpers based on `pt_regs` hooks.

## Important APIs/Data Structures
- Data declarations: struct `task_struct`, struct `pt_regs`.

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation. Configuration branches visible here include `CONFIG_HAVE_ARCH_SECCOMP_FILTER`. Error paths are encoded as negative errno-style values where the fallback cannot complete the requested architecture operation.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: `CONFIG_HAVE_ARCH_SECCOMP_FILTER`.

## Integration Points
It participates in ABI-facing entry or user-memory paths, so type sizes and fault handling are part of the contract. Integration is mainly through architecture include wrappers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- ABI and user-access helpers must preserve type width, sign extension, and fault-return behavior for both native and compat tasks.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_HAVE_ARCH_SECCOMP_FILTER`.
- Syscall ABI selftests, seccomp tests, and compat build coverage are important because most behavior is observed at process-entry boundaries.
