# Research: sources/llvm-project/compiler-rt/lib/orc/elfnix_tls.x86-64.S

## Purpose

`elfnix_tls.x86-64.S` provides the x86-64 ELF TLS address trampoline for ORC-managed TLS. It saves caller-visible register state, calls the C++ TLS helper, restores state, and returns a TLS address in `%rax`.

## Important APIs and Data Structures

The exported symbol is `___orc_rt_elfnix_tls_get_addr` on x86-64. It calls `__orc_rt_elfnix_tls_get_addr_impl`.

## Control Flow

The function sets up an aligned frame, saves selected GPRs and XMM registers into a 512-byte save area, calls the helper with the incoming TLS descriptor argument, restores the saved registers, tears down the frame, and returns.

## Dependencies

The file depends on x86-64 AT&T assembly syntax, SSE `movdqa` save/restore support, and the ELFNix TLS helper in `elfnix_platform.cpp`.

## Integration Points

JITed x86-64 ELF code calls this symbol from TLS access sequences when resolving ORC runtime thread-local variables. It is paired with the thread-data registration and TLV manager in the ELFNix platform runtime.

## Risks

Stack alignment and register preservation are required for transparent TLS access. The save set must cover registers that generated TLS access code expects to survive. No fast path is present, so all accesses pay the helper-call cost.

## Test and Build Signals

Build signals are successful x86-64 assembly. Runtime signals include stable register contents across TLS calls and correct per-thread TLS storage returned in `%rax`.
