# Research: sources/linux/include/asm-generic/syscalls.h

## Purpose
Declares generic system-call entry points and compatibility aliases.

## Important APIs/Data Structures
- This header is mostly declarative glue: it exposes include guards, include dependencies, or linker/ABI constants rather than standalone C functions.

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation. Architecture-provided symbols can short-circuit defaults through guards such as `sys_mmap`, `sys_mmap2`, `sys_rt_sigreturn`.

## Dependencies
- Includes: `<linux/compiler.h>`, `<linux/linkage.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It participates in ABI-facing entry or user-memory paths, so type sizes and fault handling are part of the contract. Integration is mainly through architecture include wrappers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- ABI and user-access helpers must preserve type width, sign extension, and fault-return behavior for both native and compat tasks.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Syscall ABI selftests, seccomp tests, and compat build coverage are important because most behavior is observed at process-entry boundaries.
