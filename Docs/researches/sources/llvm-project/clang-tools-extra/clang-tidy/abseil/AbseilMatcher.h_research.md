# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/AbseilMatcher.h

## Purpose
`AbseilMatcher.h` defines a reusable AST matcher for detecting nodes whose spelling location comes from Abseil headers.

## Important APIs/Data Structures
The important API is the polymorphic matcher `isInAbseilFile`, usable for `Decl`, `Stmt`, `TypeLoc`, and `NestedNameSpecifierLoc`. It checks the spelling file path for `absl/` followed by a known Abseil library directory.

## Control Flow
The matcher obtains the AST context source manager, maps the node begin location to a spelling location, retrieves the file entry, strips up to the `absl/` prefix, and tests the remaining path against a constexpr list of Abseil library names.

## Dependencies
It depends on Clang AST context, AST matchers, source manager/file entries, LLVM algorithms, and string refs.

## Integration Points
Abseil clang-tidy checks can use it to avoid diagnosing declarations or references that originate inside Abseil implementation headers rather than user code.

## Risks
Path matching is substring-based and assumes a conventional `absl/<library>` layout. It returns false for invalid locations or missing file entries. New Abseil top-level directories require updating the hard-coded list.

## Test/Build Signals
Build signals are matcher compilation for all supported node types. Test signals include matches for files under listed `absl/` libraries and non-matches for user files or unrelated paths.

