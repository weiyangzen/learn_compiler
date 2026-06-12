# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SignalHandlerCheck.h

## Purpose
Analyzes functions installed with `signal()` and reports operations that are not allowed or cannot be proven async-signal-safe, including unsafe standard calls and pre-C++17 C++ constructs. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SignalHandlerCheck` stores an `AsyncSafeFunctionSetKind`, conforming function sets, `CallGraph`, recursive checking helpers, standard function safety lookup, and call-chain reporting. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`, `clang/Analysis/CallGraph.h`, `llvm/ADT/DepthFirstIterator.h`, `llvm/ADT/StringSet.h`. Declared classes include `SignalHandlerCheck`, `AsyncSafeFunctionSetKind`. Enum classes include `AsyncSafeFunctionSetKind`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`, `clang/Analysis/CallGraph.h`, `llvm/ADT/DepthFirstIterator.h`, `llvm/ADT/StringSet.h`. Declared classes include `SignalHandlerCheck`, `AsyncSafeFunctionSetKind`. Enum classes include `AsyncSafeFunctionSetKind`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Call-graph incompleteness, external functions, overloaded declarations, and standard-library recognition can cause conservative warnings or missed unsafe calls; C++ construct filtering differs before and after C++17.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include enum option serialization, C++ language gating, diagnostics for lambdas/external calls/standard calls, and note chains from handler registration to unsafe callee.
