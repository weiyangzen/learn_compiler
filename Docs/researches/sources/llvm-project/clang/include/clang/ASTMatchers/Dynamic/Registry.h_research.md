# Research: sources/llvm-project/clang/include/clang/ASTMatchers/Dynamic/Registry.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/ASTMatchers/Dynamic/Registry.h`
- Purpose: central dynamic matcher registry interface, allowing construction, lookup, completion, and binding of matchers by name.
- Important symbols:
  - `MatcherDescriptorPtr`: owning wrapper around forward-declared `MatcherDescriptor`; custom because `unique_ptr` cannot destroy incomplete type here.
  - `MatcherCtor`: opaque handle (`const MatcherDescriptor *`).
  - `MatcherCompletion`: completion item with `TypedText`, declaration text, and `Specificity`.
  - `Registry` static APIs: `lookupMatcherCtor`, `constructMatcher`, `constructBoundMatcher`, `buildMatcherCtor`, completion helpers, `nodeMatcherType`, `isBuilderMatcher`.
- Dependencies: `Diagnostics`, `VariantValue`, LLVM `ArrayRef`/`StringRef`.
- Integration role: `Parser::RegistrySema` delegates almost entirely here. This is the name-to-constructor bridge for runtime matcher creation.
- Risks / subtle points:
  - `Specificity == 0` is documented as trivial always/never matcher and should be excluded from completions; completion consumers must honor that contract.
  - Binding is a second step via `constructBoundMatcher`; non-bindable matchers fail dynamically rather than at C++ compile time.
- Study notes: because descriptors are opaque in this header, the key thing to understand is the API shape and ownership model, not implementation details.
