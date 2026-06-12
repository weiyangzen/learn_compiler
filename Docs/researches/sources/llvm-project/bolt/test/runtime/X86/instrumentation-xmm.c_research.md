# Research: sources/llvm-project/bolt/test/runtime/X86/instrumentation-xmm.c

## Purpose
This test ensures the BOLT instrumentation runtime preserves XMM registers used for floating-point arguments.

## Important APIs and Data Structures
Important APIs are `foo(float)`, `fptr_t`, global function pointer `func`, and `main()`, which calls through the pointer with `42`.

## Control Flow
The test compiles without inlining, instruments the binary, runs it, and checks that `foo` receives the correct float value.

## Dependencies
It depends on x86_64 ABI floating-point calling convention, BOLT runtime instrumentation, clang, and FileCheck.

## Integration Points
It integrates register preservation guarantees with indirect-call instrumentation.

## Risks
If the runtime handler clobbers XMM argument registers, the printed float changes even though integer state may look correct.

## Test/Build Signals
Signals are program output `a = 42.000000` from the instrumented binary.
