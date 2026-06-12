# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ReservedIdentifierCheck.h

## Purpose
Reports declarations or macros whose identifiers are reserved to the implementation, with an inverse mode for enforcing reserved-style names when desired. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`ReservedIdentifierCheck` extends `RenamerClangTidyCheck`; it defines `AllowedIdentifiers`, regex parsing, `Invert`, failure classification, replacement generation, and diagnostic metadata. Header-level state and overrides are the important API surface. Includes visible here: `../utils/RenamerClangTidyCheck.h`, `optional`, `string`, `vector`. Declared classes include `ReservedIdentifierCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../utils/RenamerClangTidyCheck.h`, `optional`, `string`, `vector`. Declared classes include `ReservedIdentifierCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Reserved-name rules are subtle and differ by language context; generated fixups can collide with existing names; invalid allow-list regexes are diagnosed but then ignored.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Test/build signals include regex option handling, macro and declaration paths, inverse mode, and generated replacement strings; the source notes a TODO for keywords and implementation-defined names.
