# Research: sources/llvm-project/bolt/test/runtime/X86/instrumentation-pie.c

## Purpose
This test checks BOLT runtime instrumentation and profile reuse for an x86_64 PIE executable.

## Important APIs and Data Structures
Important functions are `foo`, recursive `fib`, `bar`, and `main`; only `fib` output is used for validation.

## Control Flow
The test builds a PIE, instruments it to collect fdata, runs with three extra arguments, optimizes using the fdata, and runs the optimized binary again.

## Dependencies
It depends on clang PIE support, BOLT runtime instrumentation, fdata consumption, and FileCheck.

## Integration Points
It integrates PIE relocation handling with instrumentation and hfsort/ext-tsp optimization.

## Risks
PIE address randomization and relocations must be handled correctly for both instrumentation and later profile application.

## Test/Build Signals
Signals are both instrumented and optimized binaries printing `fib(4) = 3`.
