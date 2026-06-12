# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stacktrace.cpp

## Purpose
This file implements architecture-sensitive fast stack unwinding helpers and PC adjustment logic for sanitizer stack traces. It is the core low-level unwinder for most non-Sparc targets.

## Important APIs/Data Structures
Important methods are `StackTrace::GetNextInstructionPc`, `GetCurrentPc`, `BufferedStackTrace::Init`, `UnwindFast`, `PopStackFrames`, and `LocatePcInTrace`. The helper `GetCanonicFrame` normalizes frame-pointer interpretation, especially on ARM.

## Control Flow
`GetNextInstructionPc` adjusts return addresses according to architecture-specific instruction sizes and, on AArch64, strips PAC bits first. `UnwindFast` seeds the trace with the supplied PC, validates stack bounds, then walks frame pointers upward while extracting return PCs from ABI-specific slots until alignment, bounds, or depth checks fail.

## Dependencies
It depends on common runtime helpers, platform macros, `sanitizer_flags.h`, and `sanitizer_ptrauth.h`. The fast unwinder assumes frame-pointer-based stacks and uses macros like `GET_CALLER_PC`.

## Integration Points
Higher-level unwind entry points in `sanitizer_stacktrace_libcdep.cpp` decide when to call this fast path. The produced traces later flow into stack depots, symbolization, and printed reports.

## Risks
The logic is ABI-sensitive and deliberately heuristic on some targets, especially ARM frame canonicalization and RISC-V variable instruction sizing. Any target compiled without frame pointers or with unusual prologues can yield short or incorrect traces.

## Test/Build Signals
The build matrix itself validates many architecture branches. Runtime confidence comes from unwinder tests on frame-pointer-enabled binaries and from matching symbolized stacks against expected call chains.
