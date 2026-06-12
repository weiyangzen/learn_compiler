# Research: sources/llvm-project/compiler-rt/lib/orc/elfnix_tls.ppc64.S

## Purpose

`elfnix_tls.ppc64.S` supplies the PowerPC64 ELF TLS access trampoline for ORC-managed TLS. It prepares the TOC and stack frame, calls the shared C++ TLS address helper, and returns the address to JITed code.

## Important APIs and Data Structures

The exported symbol on PowerPC64 is `___orc_rt_elfnix_tls_get_addr`. It calls `__orc_rt_elfnix_tls_get_addr_impl`.

## Control Flow

The trampoline establishes `r2` as the TOC pointer relative to its entry symbol, saves the link register, creates a small stack frame, branches to the C++ TLS helper, restores the frame and link register, and returns with the helper's result.

## Dependencies

The file depends on PowerPC64 assembly syntax, ELF TOC conventions, and the C++ helper implemented in `elfnix_platform.cpp`.

## Integration Points

JITed PPC64 ELF TLS sequences target this symbol when they need an ORC runtime thread-local address. It is the architecture-specific bridge to the common ELFNix TLV manager.

## Risks

TOC setup is target-specific and fragile if code model assumptions change. The stack frame and link-register save/restore must match the PPC64 ABI. Like other ORC TLS stubs, it currently lacks a repeat-access fast path.

## Test and Build Signals

Build signals are successful assembly under `__powerpc64__`. Runtime signals include TLS address resolution without link-register corruption and distinct storage for each thread.
