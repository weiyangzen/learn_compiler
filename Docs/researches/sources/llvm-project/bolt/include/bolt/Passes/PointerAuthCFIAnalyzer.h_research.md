# Research: sources/llvm-project/bolt/include/bolt/Passes/PointerAuthCFIAnalyzer.h

## Purpose
Declares an analyzer for pointer-authentication return-address CFI state. It classifies functions or instructions and may mark functions ignored when their pointer-auth CFI cannot be safely handled.

## Important APIs/Data Structures
`PointerAuthCFIAnalyzer` derives from `BinaryFunctionPass` and contains `IgnoreMutex` because `setIgnored()` is not thread-safe under parallel function processing. It exposes `runOnFunctions()` and per-function `runOnFunction()`.

## Control Flow
`runOnFunctions()` processes functions, each `runOnFunction()` analyzes pointer-auth CFI state and returns whether the function is acceptable or changed. Ignored-state updates are serialized through the mutex.

## Dependencies
Depends on `BinaryPasses.h`, BOLT function ignore state, pointer-auth/CFI instruction semantics, and C++ mutex support.

## Integration Points
Feeds `PointerAuthCFIFixup` and later AArch64 pointer-auth-safe rewriting by identifying functions with valid or invalid RA state tracking.

## Risks
Thread safety is explicit: ignoring functions without the mutex would race. Analysis mistakes can either skip optimizable functions or allow unsafe transformations on functions with unknown RA state.

## Test/Build Signals
Signals include deterministic ignored-function sets under parallel runs, correct pass name `pointer-auth-cfi-analyzer`, and downstream fixup seeing only supported function states.
