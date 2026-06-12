# Research: sources/libunwind/src/ppc64/Gstep.c

## Purpose
Implements PPC64 frame stepping. It prefers DWARF unwinding, falls back to stack back-chain heuristics, reconstructs Linux/FreeBSD signal frames from `ucontext` offsets, restores vector-register locations when available, and repairs TOC state after PLT calls.

## Important APIs/Data Structures
Main API is `unw_step(unw_cursor_t *cursor)`. Important structures are `struct cursor`, the local `stack_frame_t`, DWARF location arrays, and the `ucontext_i.h` offset macros for GPR/FPR/vector access.

## Control Flow
It starts with `dwarf_step()`. If DWARF fails with `-UNW_ENOINFO`, non-signal frames fall back to reading the back chain and saved LR from a PPC64 stack frame; signal frames rebuild the cursor from a saved `ucontext` record after the trampoline frame and populate GPR, FPR, CR/XER/LR/NIP, and optional vector locations. After any successful step it checks whether the next instruction matches the ABI-specific PLT `ld r2,...(r1)` pattern and, if so, reconstructs `R2` from the caller frame.

## Dependencies
Depends on `unwind_i.h`, `ucontext_i.h`, `remote.h`, `<signal.h>`, the DWARF engine, and PPC64 ABI rules such as ELFv1 vs ELFv2 TOC save offsets.

## Integration Points
Core integration point for PPC64 stack walking. Save-location, resume, and proc-info logic all depend on the CFA/IP/register locations it produces.

## Risks
Major risks are explicit in the source: signal-frame assumptions can crash if `SA_SIGINFO` context layout is not present; CR reconstruction is acknowledged as probably incomplete; fallback back-chain unwinding recovers only a subset of registers; TOC repair relies on a very specific PLT instruction pattern.

## Test/Build Signals
Build signal is strong because this file touches many OS and ABI details. Runtime signal requires testing normal frames, signal frames, and PLT-heavy PIC code on PPC64.
