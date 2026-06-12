# Research: sources/libunwind/src/x86_64/Gos-solaris.c

## Purpose
Provides Solaris-specific x86_64 signal-frame detection and manual unwinding for saved `ucontext_t` state.

## Important APIs/Data Structures
`unw_is_signal_frame()`, `x86_64_handle_signal_frame()`, `x86_64_r_uc_addr()`, `x86_64_sigreturn()`.

## Control Flow
Treats RIP `-1` as a Solaris signal trampoline marker, computes the saved `ucontext_t` address just past a small `sigframe`, reloads CFA from saved RSP, nulls all locations, and repoints register locations into the context image. `x86_64_sigreturn()` is intentionally unimplemented and aborts.

## Dependencies
Uses [ucontext_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/ucontext_i.h), [unwind_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/unwind_i.h), and Solaris syscall-related headers.

## Integration Points
This backend is the Solaris peer of `Gos-linux.c` and `Gos-freebsd.c`; `Los-solaris.c` compiles the local-only variant.

## Risks
Resume is a hard abort, so Solaris signal-context unwinding is one-way in this file. The RIP sentinel and offset assumptions are also ABI-coupled.

## Test/Build Signals
No Solaris-specific test source is listed here; signal-frame correctness would surface through the generic signal backtrace and resume tests if built on Solaris.
