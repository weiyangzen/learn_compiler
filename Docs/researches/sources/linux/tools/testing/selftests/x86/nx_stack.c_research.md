# Research: sources/linux/tools/testing/selftests/x86/nx_stack.c

## Purpose
Tests that process stacks remain non-executable and that stack growth near guard boundaries behaves correctly when execution faults are forced from generated stack addresses.

## Important APIs/Data Structures
Defines assembly entry points `make_stack1` and `make_stack2`, signal handlers `sigsegv` and `sigtrap`, global state `test_state`/`stack_min_addr`, and register macros selecting `RIP`/`EIP` and `RDI`/`EDI` by word size.

## Control Flow
`main()` installs SIGSEGV and SIGTRAP handlers, probes stack limits, invokes the assembly helpers, and drives staged faults. `sigsegv()` validates whether the fault came from executing stack memory or stack expansion, advances the instruction pointer or terminates on unexpected state, while `sigtrap()` records trap progress.

## Dependencies
Uses POSIX signal/ucontext APIs, `mmap`/resource stack behavior, architecture register names, and the local assembly labels embedded in the same source.

## Integration Points
Part of x86 selftests for NX stack enforcement and signal recovery; it exercises kernel page-fault, stack-growth, and signal-frame register reporting paths.

## Risks
Highly dependent on exact ucontext register layout, page size assumptions, compiler treatment of inline assembly, and kernel stack guard semantics; unexpected SIGSEGV locations are treated as hard failures.

## Test/Build Signals
A passing run exits after all staged SIGSEGV/SIGTRAP checks match expected addresses and state transitions; build requires x86 signal register definitions and executable assembly stubs.
