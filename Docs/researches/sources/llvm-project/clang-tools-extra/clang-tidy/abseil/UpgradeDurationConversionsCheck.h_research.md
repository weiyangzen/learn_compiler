# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/UpgradeDurationConversionsCheck.h

## Purpose
finds deprecated implicit `int64_t` conversions in Abseil duration arithmetic and factories.

## Important APIs/Data Structures
- `UpgradeDurationConversionsCheck : ClangTidyCheck`
- `UpgradeDurationConversionsCheck`
- `isLanguageVersionSupported`

## Control Flow
The file declares the check class, constructor, clang-tidy lifecycle overrides, and any persistent option or helper state. Runtime enters through the owning module factory, then clang-tidy calls matcher registration, optional preprocessor callback registration, `check()`, and option storage according to these declarations.

## Dependencies
Direct includes: `"../ClangTidyCheck.h"`, `"clang/Basic/SourceLocation.h"`, `"llvm/ADT/DenseSet.h"`.

## Integration Points
Included by the paired implementation and the `abseil` module registration path; declarations define the class contract that check factories instantiate.

## Risks
template instantiations can duplicate diagnostics or hide dependent semantics; header/implementation drift can break module registration or option serialization.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: paired implementation tests instantiate this declaration and keep module registration valid.
