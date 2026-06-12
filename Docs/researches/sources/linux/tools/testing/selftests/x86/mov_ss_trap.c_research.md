# Research: sources/linux/tools/testing/selftests/x86/mov_ss_trap.c

## Purpose
This x86 selftest validates debug-trap and signal behavior around `mov ss`/`pop ss`, especially interactions with hardware watchpoints, syscall/sysenter transitions, and signal handlers.

## Important APIs/Data Structures
It uses ptrace/debug-register setup via inline syscalls, signal handlers for `SIGTRAP`, `SIGSEGV`, and related signals, `ucontext_t` instruction-pointer access, `sigsetjmp`, and architecture-specific register macros.

## Control Flow
The program enables a watchpoint, installs handlers, runs instruction sequences that load SS and trigger traps, validates whether handlers return or longjmp correctly, and exercises x86_64-specific syscall paths where present.

## Dependencies
It depends on x86 debug register behavior, signal delivery semantics, ptrace/prctl-related process state, and architecture-specific inline assembly.

## Integration Points
The x86 Makefile builds it for both 32-bit and 64-bit target sets. It uses `helpers.h` for signal-handler installation.

## Risks
Trap ordering around `mov ss` is subtle and historically bug-prone. Virtualization or kernel changes in debug exception delivery can alter observed behavior.

## Test/Build Signals
The test prints named signals and `[OK]`/`[FAIL]` status for scenarios; unexpected signal delivery or missing traps results in nonzero failure.
