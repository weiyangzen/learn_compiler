# Research: sources/llvm-project/compiler-rt/lib/orc/elfnix_tls.aarch64.S

## Purpose

`elfnix_tls.aarch64.S` provides the AArch64 ELF TLS descriptor resolver trampoline for ORC runtime TLS variables. It preserves register state, obtains the thread pointer, calls the C++ resolver helper, and returns the per-thread offset expected by the TLS descriptor ABI.

## Important APIs and Data Structures

The exported symbol is `___orc_rt_elfnix_tlsdesc_resolver` on AArch64/arm64 targets. It calls `___orc_rt_elfnix_tlsdesc_resolver_impl`, passing the TLS descriptor and thread pointer.

## Control Flow

The trampoline allocates register save space, saves general-purpose and SIMD registers, reads `TPIDR_EL0` into the second argument register, branches to the C++ resolver implementation, restores every saved register, releases the stack space, and returns with the resolver result in `x0`.

## Dependencies

The file depends on AArch64 assembly syntax, `builtins/assembly.h` for `TEXT_SECTION`, the platform C++ helper in `elfnix_platform.cpp`, and the ELF TLS descriptor calling convention.

## Integration Points

JITed AArch64 ELF code can use this resolver in TLS descriptors for ORC-managed thread-local storage. It connects generated TLS access sequences to the runtime TLV manager.

## Risks

Register preservation and stack alignment are ABI-critical. The helper name has the triple-underscore spelling used by this runtime, and mismatched symbol naming would break links. The file contains no fast path, so repeated TLS access always enters the helper path.

## Test and Build Signals

Build signals are successful assembly only on `__arm64__` or `__aarch64__` targets. Runtime signals include correct TLS values per thread and no register corruption across TLS descriptor calls.
