# Research: sources/llvm-project/clang-tools-extra/clang-tidy/android/ComparisonInTempFailureRetryCheck.h

## Purpose
reports top-level comparisons passed into `TEMP_FAILURE_RETRY`-style macros.

## Important APIs/Data Structures
- `ComparisonInTempFailureRetryCheck : ClangTidyCheck`

## Control Flow
The file declares the check class, constructor, clang-tidy lifecycle overrides, and any persistent option or helper state. Runtime enters through the owning module factory, then clang-tidy calls matcher registration, optional preprocessor callback registration, `check()`, and option storage according to these declarations.

## Dependencies
Direct includes: `"../ClangTidyCheck.h"`, `"llvm/ADT/SmallVector.h"`, `"llvm/ADT/StringRef.h"`, `<string>`.

## Integration Points
Included by the paired implementation and the `android` module registration path; declarations define the class contract that check factories instantiate.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes; header/implementation drift can break module registration or option serialization.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: paired implementation tests instantiate this declaration and keep module registration valid.
