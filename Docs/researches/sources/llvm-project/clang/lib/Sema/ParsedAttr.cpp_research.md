# Research: sources/llvm-project/clang/lib/Sema/ParsedAttr.cpp

Source group: `group-004962-3c36e73913d4`
Grouped report: `Docs/researches/groups/group-004962-3c36e73913d4_research.md`

## `sources/llvm-project/clang/lib/Sema/ParsedAttr.cpp`

- Purpose: implements parsed-attribute allocation, metadata lookup, argument-count checking, and a few appurtenance/compatibility helpers around `ParsedAttr`.
- Memory management:
  - `ParsedAttr::allocated_size()` computes exact storage size for variant payload layouts (`Availability`, `TypeTagForDatatype`, `Property`, parsed type, or argument array).
  - `AttributeFactory` uses size-segregated freelists (`FreeLists`) plus bump allocation (`Alloc`) for fast churn during parsing.
  - `deallocate` optionally `memset`s reclaimed storage in debug builds.
- Pool mechanics:
  - `AttributePool::takePool` and `takeFrom` move ownership of parsed attributes between containers.
  - `reclaimPool` returns all pooled attrs to the factory freelists.
- Metadata/dispatch:
  - `#include "clang/Sema/AttrParsedAttrImpl.inc"` injects generated builtin attribute metadata.
  - `ParsedAttrInfo::get` resolves metadata by parsed kind first, then handles ignored attrs, then searches plugin-provided attribute implementations by normalized full name and syntax.
  - `getAllBuiltin()` exposes the builtin attr info table.
- Semantic helpers exposed here:
  - Accessors for min/max args, arg members, custom parsing, target specificity, stmt/type-attr classification, GCC knowledge, pragma support, expr-pack acceptance, semantic spelling, variadic-arg heuristic.
  - `diagnoseAppertainsTo`, `diagnoseMutualExclusion`, `diagnoseLangOpts`, `handleAttrWithDelayedArgs` forward into `ParsedAttrInfo`.
- Notable policy:
  - `slidesFromDeclToDeclSpecLegacyBehavior()` hardcodes a small list of standard-syntax type attrs allowed to “slide” for historical compatibility; comments explicitly say this list should shrink, not grow.
  - `hasVariadicArg()` uses `OptArgs == 15` as a sentinel heuristic rather than explicit storage.
- Dependencies visible here: AST context/identifiers/target info, `Sema`, generated attribute metadata, and plugin attribute registration.
- Integration role: this file sits between parsing and semantic attribute handling; it provides storage discipline plus attr-table-based behavior lookup used across Sema.
- Risks:
  - Free-list indexing assumes size/alignment invariants; any layout change must preserve them.
  - The plugin lookup path depends on spelling normalization and syntax rewriting (`ContextSensitiveKeyword` -> `Keyword`).
  - Sentinel-based variadic detection is compact but brittle if attribute schema limits change.
