# Research: sources/llvm-project/bolt/test/runtime/X86/instrumentation-tail-call.s

## Purpose
This regression test covers instrumentation of a function whose hot path ends in a tail call and may clobber the x86 red zone.

## Important APIs and Data Structures
Important symbols are `main` and `targetFunc`. `main` stores data below `%rsp`, restores its frame, reloads `%rax` from the red-zone area, and tail-jumps to `targetFunc`.

## Control Flow
The test instruments the binary, runs it, disassembles instrumented `main` to check stack adjustment, and FileChecks fdata for a tail-call edge to `targetFunc`.

## Dependencies
It depends on x86_64 assembly, BOLT runtime instrumentation, objdump, and FileCheck.

## Integration Points
It integrates tail-call instrumentation with ABI red-zone preservation.

## Risks
If instrumentation overwrites red-zone data or fails to reserve enough stack, the target reload or tail call can break. The referenced issue is LLVM project issue 61114.

## Test/Build Signals
Signals are disassembly containing `leaq 0x80(%rsp), %rsp` and fdata line `1 main ... 1 targetFunc 0 0 1`.
