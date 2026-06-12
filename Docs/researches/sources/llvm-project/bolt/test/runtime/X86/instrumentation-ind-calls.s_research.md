# Research: sources/llvm-project/bolt/test/runtime/X86/instrumentation-ind-calls.s

## Purpose
This test checks X86 indirect-call instrumentation when the call target is addressed relative to `%rsp`, which instrumentation itself temporarily changes.

## Important APIs and Data Structures
Important symbols are `main` and `targetFunc`. The callsite is `callq *0x18(%rsp)`, with the target address saved on the stack before a dummy frame adjustment.

## Control Flow
The test builds and instruments the binary, executes it, then applies the fdata and checks finalized output for a call profile pointing to `targetFunc`.

## Dependencies
It depends on x86_64 assembly, BOLT runtime instrumentation, stack-preserving callsite handling, and FileCheck.

## Integration Points
It integrates indirect-call profiling with stack-pointer-sensitive addressing.

## Risks
Instrumentation must compensate for stack changes while saving registers; otherwise it reads the wrong call target or corrupts the stack.

## Test/Build Signals
Signals are successful program execution and `callq *0x18(%rsp) # CallProfile: 1` with `{ targetFunc: 1 }`.
