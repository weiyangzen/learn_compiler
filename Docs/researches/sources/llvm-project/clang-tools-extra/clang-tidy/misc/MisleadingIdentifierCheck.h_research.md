# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/MisleadingIdentifierCheck.h

## Purpose
Declares the clang-tidy check that finds identifiers containing right-to-left Unicode characters.

## Important APIs/Data Structures
`MisleadingIdentifierCheck` derives from `ClangTidyCheck`, has an out-of-line destructor, and overrides matcher registration and `check`.

## Control Flow
The implementation matches `NamedDecl` nodes and inspects identifier spelling during `check`.

## Dependencies
Includes the clang-tidy base class. UTF and matcher details are implementation-only.

## Integration Points
Registered in the misc module as `misc-misleading-identifier`.

## Risks
The header exposes no options, so the check is all-or-nothing. Any Unicode table tuning happens in the implementation.

## Test/Build Signals
Build should validate the simple override contract. Tests should enable the check with Unicode identifier source files.
