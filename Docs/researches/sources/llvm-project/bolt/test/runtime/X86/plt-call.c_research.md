# Research: sources/llvm-project/bolt/test/runtime/X86/plt-call.c

## Purpose
This small C runtime test checks that BOLT's PLT optimization works on X86-64 without requiring `-znow`.

## Important APIs/data structures
The only program API is `main`, which calls `puts("Success")` from libc. The test's important external structure is the PLT entry for `puts`.

## Control flow
`main` writes a fixed success string and returns zero. BOLT rewrites the binary with `--plt=all`, then the optimized binary is executed.

## Dependencies
The test uses `%clang`, libc, the platform linker, `llvm-bolt`, and `FileCheck`.

## Integration points
It integrates with BOLT's PLT rewriting path and runtime resolution behavior for dynamically linked functions.

## Risks
Incorrect PLT optimization could break lazy binding, produce a wrong call target, or make the program crash before output.

## Test/build signals
The bolted binary output must contain `Success`.
