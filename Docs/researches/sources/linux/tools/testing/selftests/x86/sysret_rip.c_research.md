# Research: sources/linux/tools/testing/selftests/x86/sysret_rip.c

## Purpose
Tests SYSRET and sigreturn behavior when returning to canonical and non-canonical instruction pointers.

## Important APIs/Data Structures
Defines `sigsegv_for_sigreturn_test()`, `sigusr1()`, `test_sigreturn_to()`, `sigsegv_for_fallthrough()`, `test_syscall_fallthrough_to()`, and `main()`.

## Control Flow
Signal handlers edit saved contexts to request returns to target RIP values. The test also arranges syscall fall-through to selected addresses, expecting either controlled SIGSEGV or successful continuation depending on canonicality and return path.

## Dependencies
Uses x86 ucontext IP editing, signal delivery, raw syscall behavior, and canonical address rules.

## Integration Points
Exercises kernel return-to-userspace validation for SYSRET and signal-return paths.

## Risks
CPU canonical-address width and kernel return-path selection can vary; a wrong handler IP adjustment can crash the test instead of producing a clean failure.

## Test/Build Signals
Passing means invalid RIP targets fault predictably and valid targets resume; build requires x86 ucontext register support.
