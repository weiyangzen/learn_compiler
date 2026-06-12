# Research: sources/libunwind/src/x86_64/Gos-freebsd.c

## Purpose
Implements FreeBSD-specific x86_64 signal-frame detection, manual frame recovery, local `ucontext_t` register mapping, and signal-return resume support.

## Important APIs/Data Structures
`unw_is_signal_frame()`, `x86_64_handle_signal_frame()`, `x86_64_r_uc_addr()`, `x86_64_sigreturn()`, `dwarf_get()`, `DWARF_LOC()`.

## Control Flow
Reads instructions around RIP to recognize either the FreeBSD `sigreturn` trampoline or a raw syscall frame. For a true signal frame it locates `sf_uc`, reloads CFA from saved RSP, repopulates register locations from `ucontext_t`, and on resume copies registers back before calling `sigreturn()`.

## Dependencies
Uses FreeBSD `ucontext.h`, `machine/sigframe.h`, offsets from [ucontext_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/ucontext_i.h), and backend cursor types from [unwind_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/unwind_i.h).

## Integration Points
Selected by the local-only wrapper `Los-freebsd.c` and by any x86_64 build targeting FreeBSD. `Gstep.c` falls back to `unw_is_signal_frame()` and `x86_64_handle_signal_frame()` when DWARF data is missing.

## Risks
The detector hard-codes instruction bytes and structure offsets, so kernel or libc trampoline drift can break unwinding. Resume correctness also depends on copying the exact preserved register set back into the FreeBSD context layout.

## Test/Build Signals
Not named directly in `tests/Makefile.am`, but it underpins signal-oriented tests such as `Gtest-bt`, `Gtest-trace`, and `Gtest-resume-sig` when run on FreeBSD.
