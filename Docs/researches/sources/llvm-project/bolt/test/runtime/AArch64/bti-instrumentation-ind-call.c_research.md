# Research: sources/llvm-project/bolt/test/runtime/AArch64/bti-instrumentation-ind-call.c

## Purpose
This test confirms BOLT currently rejects runtime instrumentation of BTI-enabled AArch64 binaries.

## Important APIs and Data Structures
The program defines function pointer type `func_ptr`, function `add`, and `main` that performs an indirect call and prints a sum.

## Control Flow
The test builds with branch protection and forced BTI, then runs `not llvm-bolt --instrument` and checks for an explicit fatal unsupported message.

## Dependencies
It depends on AArch64 BTI-enabled compilation, BOLT runtime instrumentation, and FileCheck.

## Integration Points
It integrates instrumentation feature gating with BTI binary detection.

## Risks
The risk guarded here is silently instrumenting a BTI binary before instrumentation supports valid BTI landing pads, which could produce a crashing or insecure binary.

## Test/Build Signals
Signals are a BOLT message that the binary uses BTI followed by `instrumenting binaries using BTI is not supported`.
