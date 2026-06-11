# Research: sources/llvm-project/clang/lib/ASTMatchers/Dynamic/Registry.cpp

Source group: `group-004842-ecbc9dbf6cb4`
Grouped report: `Docs/researches/groups/group-004842-ecbc9dbf6cb4_research.md`

## `sources/llvm-project/clang/lib/ASTMatchers/Dynamic/Registry.cpp`
- Purpose: static registry of all dynamic matcher constructors plus completion/type-query services.
- Important symbols:
  - `RegistryMaps`: owns `StringMap<std::unique_ptr<const MatcherDescriptor>>`.
  - Registration macros: `REGISTER_MATCHER`, `REGISTER_MATCHER_OVERLOAD`, `REGISTER_OVERLOADED_2`, `REGISTER_REGEX_MATCHER`.
  - Public API: `lookupMatcherCtor`, `constructMatcher`, `constructBoundMatcher`, `getAcceptedCompletionTypes`, `getMatcherCompletions`, `buildMatcherCtor`, `nodeMatcherType`, `isBuilderMatcher`.
- Dependencies:
  - Built on top of `Marshallers.h`, matcher globals from `ASTMatchers.h`, and LLVM `ManagedStatic`.
- Integration role:
  - Central dynamic-dispatch table mapping matcher names to runtime constructors.
  - Completion engine walks the registry and asks each descriptor whether it is convertible to currently accepted types, then synthesizes signatures/snippets.
- Risks:
  - Registry population is manual and macro-heavy; missing registrations create runtime-only gaps even when static matcher APIs exist.
  - Completion output quality depends on descriptor metadata, especially specificity and arg-kind reporting.
  - Static initialization via `ManagedStatic<RegistryMaps>` is convenient but means the full registry is built lazily/globally.
- Study notes:
  - The giant constructor list is the authoritative dynamic matcher surface for this subtree.
  - `mapAnyOf` is registered as a builder, not a normal matcher, which explains its special parse path.
