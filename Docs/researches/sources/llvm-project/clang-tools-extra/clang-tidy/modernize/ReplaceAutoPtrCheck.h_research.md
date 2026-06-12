# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/ReplaceAutoPtrCheck.h

## Purpose
Declares the `std::auto_ptr` to `std::unique_ptr` modernization check.

## Important APIs/Data Structures
`ReplaceAutoPtrCheck` derives from `ClangTidyCheck`, stores a `utils::IncludeInserter`, and overrides option storage, matcher registration, preprocessor callback registration, and match handling.

## Control Flow
The class is active for C++11 and later. The preprocessor callback path supports include insertion before `check` emits fixes.

## Dependencies
Includes `../ClangTidyCheck.h` and `../utils/IncludeInserter.h`.

## Integration Points
Registered as `modernize-replace-auto-ptr`. The header documentation explains both type replacement and ownership-transfer wrapping.

## Risks
The comment contains the behavioral contract: type replacement alone is insufficient because `auto_ptr` copy operations transfer ownership. Implementation changes must preserve both halves.

## Test/Build Signals
Build confirms include-inserter availability. User-facing tests should verify the documented before/after behavior, including the `<utility>` dependency.
