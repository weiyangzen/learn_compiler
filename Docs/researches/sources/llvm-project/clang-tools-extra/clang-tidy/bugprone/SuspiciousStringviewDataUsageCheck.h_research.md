# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousStringviewDataUsageCheck.h

## Purpose
Warns when `string_view::data()` is passed to APIs likely expecting a NUL-terminated string, because string_view data need not be terminated. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SuspiciousStringviewDataUsageCheck` stores configured `StringViewTypes` and `AllowedCallees`, has traversal-kind and language-version overrides, and matches calls using `.data()` results. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousStringviewDataUsageCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousStringviewDataUsageCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. APIs that accept pointer+length or tolerate non-terminated data must be allow-listed; aliases and wrappers need configuration; dataflow through temporaries is syntactically limited.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include option defaults, allowed callee filtering, C++ gating, and diagnostics on `.data()` argument use.
