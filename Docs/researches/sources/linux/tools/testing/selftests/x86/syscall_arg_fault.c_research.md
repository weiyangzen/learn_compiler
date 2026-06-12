# Research: sources/linux/tools/testing/selftests/x86/syscall_arg_fault.c

## Purpose
Tests kernel handling of faulting syscall arguments and instruction-pointer recovery for syscall instructions that intentionally reference bad user memory.

## Important APIs/Data Structures
Uses handlers `sigsegv_or_sigbus()`, `sigtrap()`, `sigill()`, architecture `REG_AX`/`REG_IP` macros, `setjmp` recovery, and inline assembly syscall probes.

## Control Flow
`main()` installs signal handlers, constructs invalid syscall argument scenarios, runs raw syscall instructions, and uses handler-updated state to decide whether the kernel returned errno, delivered the expected fault, or left registers/IP in a bad state.

## Dependencies
Uses POSIX signals, ucontext register access, raw syscall ABI knowledge, errno, and x86 instruction encodings.

## Integration Points
Covers syscall entry fault paths, exception fixup, and signal delivery for invalid userspace pointers.

## Risks
Fault signal choice can differ by mapping and architecture mode; inline assembly and register expectations are brittle across compiler options and libc header variants.

## Test/Build Signals
Success is normal exit after all invalid-argument paths produce expected errno or signal recovery; unexpected SIGILL/SIGSEGV is reported as failure.
