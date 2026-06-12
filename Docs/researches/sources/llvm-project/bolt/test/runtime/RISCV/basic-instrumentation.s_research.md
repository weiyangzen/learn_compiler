# Research: sources/llvm-project/bolt/test/runtime/RISCV/basic-instrumentation.s

## Purpose
This RISC-V runtime test verifies that BOLT can instrument a minimal executable, collect fdata, and reuse that profile.

## Important APIs and Data Structures
The assembly defines `main` and `f`. `main` saves `ra`, calls `f`, restores `ra`, returns zero, and `f` immediately returns.

## Control Flow
The test compiles the program, instruments it with BOLT, runs the instrumented binary to produce fdata, checks that `f` has a call count, and then runs BOLT again using that profile.

## Dependencies
It depends on RISC-V compilation, BOLT runtime instrumentation, fdata output, and FileCheck.

## Integration Points
It integrates RISC-V runtime instrumentation with profile-guided BOLT rewriting.

## Risks
Because this is minimal, missing a single call record indicates basic instrumentation failure. Toolchain target availability is required.

## Test/Build Signals
Signals are generated fdata containing `f 0 0 1` and successful profile-consuming BOLT invocation.
