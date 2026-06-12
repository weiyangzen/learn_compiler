# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousMissingCommaCheck.h

## Purpose
Finds adjacent string literals in initializer lists that are likely missing a comma and have been implicitly concatenated. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SuspiciousMissingCommaCheck` stores `SizeThreshold` and `RatioThreshold`, matches initializer lists of string literals, and counts concatenated literal patterns. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousMissingCommaCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousMissingCommaCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Intentional concatenation in tables can look suspicious; thresholds must balance noise and missed bugs; macros can alter perceived initializer structure.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include option serialization for size/ratio thresholds and diagnostics only when concatenation is uncommon enough in the list.
