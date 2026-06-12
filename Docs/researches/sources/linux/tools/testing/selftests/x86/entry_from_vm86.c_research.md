# Research: sources/linux/tools/testing/selftests/x86/entry_from_vm86.c

## Purpose
This 32-bit x86 selftest validates kernel entry behavior from vm86 mode, including signal delivery, syscall/int behavior, and UMIP-related instruction handling.

## Important APIs/Data Structures
It uses `struct vm86plus_struct`, `sys_vm86`, signal `ucontext_t`, a low memory test area at `load_addr`, and helper signal installation from `helpers.h`.

## Control Flow
The program maps low memory, prepares vm86 code snippets, enters vm86 with selected EIP values through `do_test()`, validates expected signals or register effects, runs UMIP instruction tests, and counts errors.

## Dependencies
It depends on 32-bit x86 support, the `vm86` syscall/API, signal semantics, and low-address mapping permissions.

## Integration Points
The x86 Makefile lists it as `TARGETS_C_32BIT_ONLY`, so it is only built when 32-bit compilation works.

## Risks
Modern systems may lack vm86 support or restrict low memory mappings. Signal expectations are tightly coupled to kernel entry/exit behavior.

## Test/Build Signals
The test prints per-case success/failure information and exits nonzero when `nerrs` is nonzero. Build absence on non-32-bit-capable hosts is expected.
