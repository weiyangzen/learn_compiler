# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SignedBitwiseCheck.h

## Purpose
Warns on bitwise operators used with signed integer operands, with special handling for standard bitmask enum patterns and positive integer literal suppression. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SignedBitwiseCheck` is a `ClangTidyCheck` with option `IgnorePositiveIntegerLiterals`; it builds matchers for binary and unary bitwise operations and helper matchers for signedness. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SignedBitwiseCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SignedBitwiseCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Signedness through typedefs, promotions, and enum bitmask idioms can be hard to classify; loosening literal handling can hide real bugs.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Build/test signals include both unary and binary operators, option toggles, std bitmask exclusions, and diagnostic binding for operand/operator locations.
