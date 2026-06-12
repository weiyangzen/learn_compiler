# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseEmplaceCheck.h

## Purpose
Declares the emplace modernization check.

## Important APIs/Data Structures
Stores `IgnoreImplicitConstructors` plus vectors of `StringRef` for configured container/function/type groups.

## Control Flow
The class is active for C++11 and later. It registers matchers, checks matches, and stores serialized option lists.

## Dependencies
Includes `../ClangTidyCheck.h`, `<string>`, and `<vector>`.

## Integration Points
Registered as `modernize-use-emplace`. The header comment focuses on `std::vector` temporaries, while the implementation supports broader configurable containers.

## Risks
The stored `StringRef` vectors are built from option strings; lifetime must remain tied to option storage initialized in the constructor.

## Test/Build Signals
Build validates the declaration of all option-backed members. Tests should confirm default and custom option serialization.
