# Research: sources/linux/tools/testing/selftests/x86/xstate.c

## Purpose
Tests x86 extended processor state save/restore across context switches, ptrace injection, and signal frames.

## Important APIs/Data Structures
Uses helpers from `xstate.h`, `struct futex_info`, `xgetbv()`, `get_xstatebv()`, xstate load/copy/validate helpers, thread orchestration functions, `test_context_switch()`, ptrace helpers, signal helpers, and `test_xstate()`.

## Control Flow
The program discovers supported xfeatures, creates randomized XSAVE buffers, switches among threads pinned to CPU0, validates that state persists, forks ptrace scenarios to read/write xstate, and inspects signal frame fpstate for expected xstate content.

## Dependencies
Depends on pthreads, futex/syscall behavior, CPUID/XGETBV/XSAVE/XRSTOR instructions, ptrace regsets, signal frames, and definitions from `xstate.h`.

## Integration Points
Covers kernel FPU/xstate management across scheduler, signal, and debugger interfaces.

## Risks
Feature availability varies by CPU and kernel; malformed xstate buffers can #GP, and ptrace regset support must match discovered xfeatures.

## Test/Build Signals
Pass requires identical expected xstate after each transition and clean ptrace/signal validations; unsupported features should be skipped by discovery.
