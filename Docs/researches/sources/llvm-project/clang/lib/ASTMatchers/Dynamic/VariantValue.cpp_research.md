# Research: sources/llvm-project/clang/lib/ASTMatchers/Dynamic/VariantValue.cpp

Source group: `group-004842-ecbc9dbf6cb4`
Grouped report: `Docs/researches/groups/group-004842-ecbc9dbf6cb4_research.md`

## `sources/llvm-project/clang/lib/ASTMatchers/Dynamic/VariantValue.cpp`
- Purpose: runtime polymorphic value layer for literals, node kinds, and matchers used by the dynamic parser/registry.
- Important symbols:
  - `ArgKind`: describes accepted argument categories and matcher/node kinds; `isConvertibleTo` encodes specificity.
  - `VariantMatcher` payload hierarchy:
    - `SinglePayload`
    - `PolymorphicPayload`
    - `VariadicOpPayload`
  - `VariantValue`: tagged union for `bool`, `double`, `unsigned`, `string`, `ASTNodeKind`, `VariantMatcher`.
- Dependencies:
  - Uses `DynTypedMatcher`, `ASTNodeKind`, LLVM `Twine`, and `std::optional`.
- Integration role:
  - Parser produces `VariantValue`s for literals and intermediate matcher expressions.
  - Registry/marshallers consume them for overload resolution, arg checking, and matcher construction.
  - `VariantMatcher` is the bridge from overloaded/polymorphic runtime expressions to a concrete `DynTypedMatcher`.
- Risks:
  - `VariantValue` uses manual heap allocation for `std::string`, `ASTNodeKind`, and `VariantMatcher`; copy/reset logic is explicit and easy to break if extended.
  - `VariantValue::isConvertibleTo(ArgKind::AK_Node)` visibly calls `getMatcher()` after checking `isNodeKind()`, which is suspicious in the shown code and worth validating against the header/API contract.
  - `PolymorphicPayload::getTypedMatcher()` prefers exact matches; ambiguous non-exact conversions remain unresolved.
- Study notes:
  - Specificity scores come from inheritance distance (`100 - Distance`) for matcher/node kinds; these feed completion ranking and overload selection behavior.
  - `VariadicOpPayload` keeps the operator unevaluated until a concrete target matcher kind is requested.
