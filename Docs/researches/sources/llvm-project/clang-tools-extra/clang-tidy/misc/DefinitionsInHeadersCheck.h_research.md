# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/DefinitionsInHeadersCheck.h

## Purpose
Declares `DefinitionsInHeadersCheck`, a C++11 clang-tidy check for definitions in header files that may violate the one-definition rule.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck`, defines a constructor, gates support to C++11, and overrides `registerMatchers` and `check`.

## Control Flow
The header exposes only matcher registration and match processing. All filtering and diagnostics occur in the implementation file.

## Dependencies
Includes only the clang-tidy base class. The implementation supplies AST matcher and file-extension dependencies.

## Integration Points
Used by `DefinitionsInHeadersCheck.cpp` and registered in `MiscTidyModule.cpp` as `misc-definitions-in-headers`. It relies on base-class header extension options.

## Risks
The language gate excludes pre-C++11 builds. Minimal state keeps the check simple but means all configuration comes from inherited clang-tidy behavior.

## Test/Build Signals
Build should verify override signatures. Tests should confirm the check is not active outside supported C++ language modes.
