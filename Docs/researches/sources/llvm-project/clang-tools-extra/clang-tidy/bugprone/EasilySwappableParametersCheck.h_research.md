# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/EasilySwappableParametersCheck.h

Purpose
- Declares the configurable easily-swappable-parameters check.

Important APIs/data structures
- Class stores `MinimumLength`, ignored name/type suffix vectors, `QualifiersMix`, `ModelImplicitConversions`, `SuppressParametersUsedTogether`, and `NamePrefixSuffixSilenceDissimilarityThreshold` as const public members.

Control flow
- Constructor parses options; implementation registers function matchers and performs analysis.

Dependencies
- Depends on `ClangTidyCheck.h`.

Integration points
- Included by module registration; implementation uses public option members from helper namespaces.

Risks
- Public const option fields make construction-time option parsing the only configuration point; names must stay synchronized with docs/tests.

Test/build signals
- Build and option serialization tests validate it.
