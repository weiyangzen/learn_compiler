# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousMemsetUsageCheck.h

## Purpose
Detects common `memset` mistakes: using character `'0'` instead of zero, fill values outside unsigned-char range, and swapped fill/size arguments. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SuspiciousMemsetUsageCheck` is a `ClangTidyCheck` with `TK_IgnoreUnlessSpelledInSource`, matchers for three `memset` misuse patterns, and fix-it generation for simple replacements/swaps. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousMemsetUsageCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousMemsetUsageCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Argument swapping fix-its require reliable source text; non-constant fill values may be unclassified; some out-of-range values rely on intentional truncation.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include the three matcher bindings, APSInt evaluation, traversal kind, and fix-it availability for char-zero and swapped-argument cases.
