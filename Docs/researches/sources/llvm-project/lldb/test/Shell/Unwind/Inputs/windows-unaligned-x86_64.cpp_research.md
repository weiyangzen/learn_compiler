# Research: sources/llvm-project/lldb/test/Shell/Unwind/Inputs/windows-unaligned-x86_64.cpp

## Purpose
C++ companion for Windows unaligned/realigned stack unwind assembly tests.

## Important APIs/Data Structures
Declares `extern "C" void call_func(void (*)(int), int)`, defines `func(int)`, and `main` that calls `call_func(func, 42)`.

## Control Flow
The parent test links this with `windows-unaligned-x86_64-asm.s`; `main` enters assembly, which calls back into `func` through a function pointer.

## Dependencies
Depends on the assembly companion defining `call_func` and Windows x86_64 calling conventions.

## Integration Points
Provides source-level frames and a typed callback for LLDB Windows unwind tests through custom assembly.

## Risks
The C/assembly ABI contract must stay aligned: function pointer signature, argument order, and extern C linkage are all required.

## Test/Build Signals
No local RUN lines; parent tests build both files and inspect unwinding.
