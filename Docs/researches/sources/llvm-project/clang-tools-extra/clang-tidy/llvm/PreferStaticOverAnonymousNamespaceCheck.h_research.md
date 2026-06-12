# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/PreferStaticOverAnonymousNamespaceCheck.h

## Purpose
Declares the LLVM style check for anonymous namespace definitions.

## Important APIs/Data Structures
`PreferStaticOverAnonymousNamespaceCheck` derives from `ClangTidyCheck`, has a custom constructor, overrides matcher registration, `check`, option storage, C++ gating, and uses `TK_IgnoreUnlessSpelledInSource`. Private state stores two boolean options.

## Control Flow
The class flow is option loading, matcher setup based on those options, and diagnostic emission for matched declarations.

## Dependencies
Depends on `../ClangTidyCheck.h` and clang-tidy option support inherited from the base class.

## Integration Points
Registered by the LLVM module under `llvm-prefer-static-over-anonymous-namespace`.

## Risks
Options are fixed at construction time as `const bool`; dynamic option changes after construction are not supported. Traversal kind prevents implicit-node noise.

## Test/Build Signals
Build and tests should verify option defaults, option persistence, and C++-only availability.
