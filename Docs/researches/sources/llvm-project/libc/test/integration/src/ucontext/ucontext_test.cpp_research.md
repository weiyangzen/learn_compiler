# Research: sources/llvm-project/libc/test/integration/src/ucontext/ucontext_test.cpp

## Purpose
Hermetic integration test for `getcontext` and `setcontext`, specifically avoiding heavier unit-test infrastructure that can perturb stack, frame, and floating-point context behavior.

## Important APIs/data structures
Uses `ucontext_t`, `LIBC_NAMESPACE::getcontext`, `LIBC_NAMESPACE::setcontext`, integration assertions, and inline x86-64 register variables/assembly.

## Control flow
`basic_stub_test` saves a context and jumps back once. The register tests seed registers, call `getcontext`, zero registers, call `setcontext`, and then assert saved values survived the context round trip.

## Dependencies
Depends on the libc ucontext type and functions plus architecture-specific register names.

## Integration points
Validates low-level ABI preservation between libc context routines and real machine state.

## Risks
The file is architecture-sensitive; compiler register allocation, inline assembly constraints, or non-x86 targets can invalidate assumptions.

## Test/build signals
Passing signals are successful return from `getcontext`, no execution past `setcontext`, and exact preservation of r12-r15, rbx/rdx, and r8-r11 values.
