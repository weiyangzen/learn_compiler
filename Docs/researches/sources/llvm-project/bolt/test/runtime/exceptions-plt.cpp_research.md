# Research: sources/llvm-project/bolt/test/runtime/exceptions-plt.cpp

## Purpose
This test verifies that BOLT PLT optimization preserves exception-handling metadata when the executable links against a DSO and uses eager binding.

## Important APIs/data structures
The program's only API is `main`, which throws `new int` and catches all exceptions.

## Control flow
`main` throws inside a `try` block, catches via `catch (...)`, returns zero on success, and returns one only if the exception path is broken.

## Dependencies
The lit commands build an empty shared object, link the C++ program with `-znow`, run `llvm-bolt --plt=all`, and execute the result.

## Integration points
It exercises PLT rewriting in the presence of C++ EH tables and dynamic linking.

## Risks
Rewriting PLT calls can accidentally desynchronize EH frame or LSDA references, leading to failed catches or process termination.

## Test/build signals
The optimized binary must exit zero; no textual output is expected.
