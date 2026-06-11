# Research: sources/llvm-project/clang/include/clang/ASTMatchers/Dynamic/VariantValue.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/ASTMatchers/Dynamic/VariantValue.h`
- Purpose: runtime type-erased value system for dynamic matcher construction, supporting literals, node kinds, and polymorphic or typed matchers.
- Important symbols:
  - `ArgKind`: dynamic type descriptor for matcher args/results (`AK_Matcher`, `AK_Node`, scalar kinds).
  - `VariantMatcher`: wrapper over single, polymorphic, or variadic-operator matchers; supports convertibility queries and typed extraction.
  - `VariantValue`: tagged union holding bool/double/unsigned/string/node kind/matcher.
- Dependencies: public `ASTMatchers.h`, internal matcher types, LLVM intrusive refcounting and standard smart pointers.
- Integration role: parser produces `VariantValue`s, registry consumes them, and `VariantMatcher` resolves overload ambiguity and target-node conversion.
- Risks / subtle points:
  - `VariantMatcher::hasTypedMatcher` requires unique convertibility; multiple viable overloads count as ambiguous and return false.
  - `VariantValue` manually manages heap-allocated members inside a raw union; copy/assignment/destruction correctness is critical.
  - `ArgKind::isConvertibleTo` specificity scoring drives both overload resolution and code completion ranking.
- Study notes: conceptually split this into “value typing” (`ArgKind`, `VariantValue`) and “matcher typing” (`VariantMatcher` plus `MatcherOps`).
