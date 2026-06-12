# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/IncorrectEnableIfCheck.cpp

## Purpose
Implements detection of incorrect `std::enable_if` usage where the type member is omitted, leaving an enable_if specialization instead of the intended dependent type.

## Important APIs/Data Structures
The matcher binds `enable_if` and `enable_if_specialization`. `check` uses source locations around the template specialization and emits insertion fix-its to add `typename` and `::type`.

## Control Flow
`registerMatchers` finds `std::enable_if` template specializations used as types in C++ code. `check` validates bound nodes, derives expansion locations, and produces a diagnostic advising `typename std::enable_if<...>::type`.

## Dependencies
Depends on the local header, `ASTContext`, and `ASTMatchFinder`. It uses `TemplateSpecializationTypeLoc`, `SourceManager`, and `FixItHint`.

## Integration Points
Integrated as a C++11-and-later clang-tidy check through the header language gate. It interacts with template type source locations and standard-library namespace/name matching.

## Risks
Fix-it correctness depends on precise specialization source locations and may be unsafe in macro expansions or unusual aliasing/spelling contexts. The check is intentionally narrow to `std::enable_if`.

## Test/Build Signals
Tests should cover missing `::type`, correct `enable_if_t`, alias templates, macro spellings, dependent contexts, and C++ language gating. Build signals include availability of template specialization location APIs.
