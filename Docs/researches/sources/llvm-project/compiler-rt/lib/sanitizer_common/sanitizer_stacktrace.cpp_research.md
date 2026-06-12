# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stacktrace.cpp

## Purpose
Implements core stack trace PC adjustment, initialization, fast frame-pointer unwinding for non-SPARC targets, and trace manipulation helpers.

## Important APIs/Data Structures
- `StackTrace::GetNextInstructionPc` handles AArch64 PAC stripping, SPARC/MIPS delay slots, RISC-V variable instruction lengths, and one-byte x86 return-address adjustment.
- `BufferedStackTrace::Init`, `UnwindFast`, `PopStackFrames`, and `LocatePcInTrace` implement shared trace operations.
- `GetCanonicFrame` normalizes ARM frame pointer conventions.

## Control Flow
Fast unwind starts with the supplied PC, validates stack top, converts BP to a canonical frame, then walks frame links until bounds/alignment fail or max depth is reached. Each iteration extracts the return PC from architecture-specific frame slots, strips PAC where needed, skips duplicate current PC, and advances the bottom bound to prevent loops.

## Dependencies
Depends on stacktrace declarations, sanitizer flags/common helpers, platform macros, and `sanitizer_ptrauth.h`.

## Integration Points
Used by runtime stack collection before storing traces in stack depot or printing reports. SPARC overrides fast unwind in its own file.

## Risks
Frame-pointer unwinding requires frame pointers and valid stack bounds. Architecture-specific frame layouts are easy to regress. RISC-V `GetNextInstructionPc` reads instruction bytes at `pc`, so invalid PCs can fault if misused.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Fast-unwind tests should cover ARM canonical frame variants, duplicate-PC suppression, invalid stack tops, and architecture PC adjustments.
