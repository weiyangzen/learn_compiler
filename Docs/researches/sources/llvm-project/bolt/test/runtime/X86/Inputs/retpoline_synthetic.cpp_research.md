# Research: sources/llvm-project/bolt/test/runtime/X86/Inputs/retpoline_synthetic.cpp

## Purpose
This C++ workload creates virtual calls suitable for retpoline and indirect-call profiling tests.

## Important APIs and Data Structures
Important structures are abstract `Base`, derived classes `Derived1`, `Derived2`, `Derived3`, and `main()` using a vector-like dynamic allocation pattern. `Foo()` virtual methods return distinct integers.

## Control Flow
Runtime parses iteration and selector arguments, creates three objects, repeatedly switches on selector, calls one virtual method, accumulates a sum, and prints it.

## Dependencies
It depends on C++ virtual dispatch, heap allocation, `atoi`, stdio, and parent build options that may enable retpolines.

## Integration Points
It integrates with BOLT tests that need synthetic indirect calls with predictable targets and counts.

## Risks
Changing loop counts, selector logic, or class names can invalidate expected profiles. Optimizations may devirtualize if the workload is changed too much.

## Test/Build Signals
Signals are parent tests comparing printed sums and BOLT's indirect-call/retpoline handling.
