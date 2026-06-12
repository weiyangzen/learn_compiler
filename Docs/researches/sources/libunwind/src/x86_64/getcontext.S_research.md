# Research: sources/libunwind/src/x86_64/getcontext.S

## Purpose
Captures the minimal x86_64 machine context libunwind needs, with both a full and a fast-trace-only entry point.

## Important APIs/Data Structures
Exports `_Ux86_64_getcontext` and hidden `_Ux86_64_getcontext_trace`; writes fields at offsets from [ucontext_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/ucontext_i.h).

## Control Flow
Stores callee-saved registers, argument registers, stack pointer, and return address into the supplied `ucontext_t`. The full entry also snapshots FP state differently for Linux/Solaris versus FreeBSD, while the trace-only entry only writes RBP/RBX/RSP/RIP for fast sampling.

## Dependencies
ABI offsets from [ucontext_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/ucontext_i.h).

## Integration Points
Feeds `unw_getcontext()` and the fast trace path used by `unw_backtrace()`. Its output is consumed immediately by `common_init()` in [init.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/init.h).

## Risks
This file hard-codes OS context layouts and FP save instructions, so any ABI drift is catastrophic. The trace-only entry is intentionally incomplete and must never be reused where full resume is expected.

## Test/Build Signals
Measured by `Gperf-simple` and `Gperf-trace`, and indirectly required by every listed local unwinding test.
