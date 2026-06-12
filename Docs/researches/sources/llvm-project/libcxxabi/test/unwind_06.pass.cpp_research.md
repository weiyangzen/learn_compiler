# Research: sources/llvm-project/libcxxabi/test/unwind_06.pass.cpp

## Purpose
Checks that exception unwinding preserves floating-point register state across many live `double` temporaries.

## Important APIs/Data Structures
Defines `try1` through `try8`, a volatile function pointer `get`, a volatile loop counter, and `foo()` with eight live `double` values checked after each caught throw.

## Control Flow
Each `tryN(true)` computes with enough floating values to encourage register allocation, throws `int`, and is caught in `foo`. After every catch, `foo` asserts its original live doubles still equal the expected values.

## Dependencies
Direct includes/imports: exception, stdlib.h, assert.h, stdio.h. Lit annotations: UNSUPPORTED: no-exceptions. Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
Unwind register save/restore bugs can corrupt non-integer registers even when catch selection works. Optimization-sensitive code generation is part of the test intent.

## Test/Build Signals
Unsupported for `no-exceptions`; success is normal exit after all floating-point preservation assertions pass.

