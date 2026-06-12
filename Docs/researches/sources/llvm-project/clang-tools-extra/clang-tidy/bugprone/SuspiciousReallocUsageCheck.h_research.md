# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousReallocUsageCheck.h

## Purpose
Detects unsafe or suspicious `realloc` patterns, especially assigning the result directly back to the original pointer and using zero-size realloc forms. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SuspiciousReallocUsageCheck` is a `ClangTidyCheck` with call/assignment matchers for `realloc` and helper logic comparing assigned variables and call arguments. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousReallocUsageCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousReallocUsageCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Wrapper allocation APIs are out of scope; dataflow beyond the immediate assignment is limited; intentional `realloc(ptr, 0)` behavior can be platform/API dependent.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include direct-assignment detection, pointer-argument identity checks, zero-size cases, and diagnostics at the `realloc` call/assignment.
