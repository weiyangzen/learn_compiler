# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ReturnConstRefFromParameterCheck.h

## Purpose
Warns when a function returns a const reference parameter as a const reference result, which can create dangling references when callers pass temporaries. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`ReturnConstRefFromParameterCheck` derives from `ClangTidyCheck`; it defines an AST matcher for `ParmVarDecl` with `[[clang::lifetimebound]]` and helpers comparing overload parameter types. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `ReturnConstRefFromParameterCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `ReturnConstRefFromParameterCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. The overload search is heuristic and the source contains FIXME notes; templates, anonymous namespaces, and overload sets can hide intended ownership behavior.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Build/test signals include C++11 gating, traversal kind, lifetime-bound suppression, and cases with/without rvalue-reference overloads.
