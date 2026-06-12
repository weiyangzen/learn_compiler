# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_exceptions.cpp

## Purpose
This file wraps language personality functions during exception unwinding so HWASan can untag stack frames that are unwound past without executing a landing pad.

## Important APIs/Data Structures
The exported symbol is `__hwasan_personality_wrapper`. Function pointer typedefs model the real personality routine, `_Unwind_GetGR`, and `_Unwind_GetCFA`. The wrapper uses frame-pointer register indexes for x86_64, AArch64, and RISC-V.

## Control Flow
The wrapper first calls the real personality function when present, otherwise continues unwinding. During cleanup phase, if unwinding continues, it reads the frame pointer and canonical frame address, then calls `TagMemory` over the stack range using the stack pointer tag.

## Dependencies
It depends on `hwasan_poisoning.h`, sanitizer common utilities, and `<unwind.h>`. It also depends on architecture-specific unwinder register numbering.

## Integration Points
Compiler-generated exception handling can route personality calls through this wrapper. It integrates stack poisoning cleanup with C++/language exception unwinding.

## Risks
Incorrect frame-pointer register indexes or assumptions about frame layout can poison the wrong stack range. The file explicitly avoids direct unwinder calls to handle multiple unwinder implementations, so the callback contract is important.

## Test/Build Signals
Exception-unwinding tests with HWASan instrumentation are the main runtime signal. Cross-architecture build success validates supported register-index branches.
