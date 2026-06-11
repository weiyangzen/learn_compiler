# Research: sources/llvm-project/clang/lib/ASTMatchers/Dynamic/Marshallers.h

Source group: `group-004842-ecbc9dbf6cb4`
Grouped report: `Docs/researches/groups/group-004842-ecbc9dbf6cb4_research.md`

## `sources/llvm-project/clang/lib/ASTMatchers/Dynamic/Marshallers.h`
- Purpose: generic marshalling framework that turns strongly typed matcher factory functions into a uniform runtime `MatcherDescriptor` API for the dynamic registry.
- Important symbols:
  - `ArgTypeTraits<T>` specializations: runtime type checking/extraction from `VariantValue` for strings, booleans, numbers, matchers, enum-like strings, regex flags, OpenMP clauses, etc.
  - `MatcherDescriptor`: abstract interface for constructing matchers, introspecting args, return kinds, overload viability, variadicity, and builder behavior.
  - Descriptor implementations:
    - `FixedArgCountMatcherDescriptor`
    - `VariadicFuncMatcherDescriptor`
    - `DynCastAllOfMatcherDescriptor`
    - `OverloadedMatcherDescriptor`
    - `RegexMatcherDescriptor`
    - `VariadicOperatorMatcherDescriptor`
    - `MapAnyOfMatcherDescriptor`
    - `MapAnyOfBuilderDescriptor`
  - Marshaller helpers/macros: `matcherMarshall0/1/2`, `variadicMatcherDescriptor`, `makeMatcherAutoMarshall(...)`.
- Dependencies:
  - Heavily tied to `ASTNodeKind`, `DynTypedMatcher`, `VariantValue`, `Diagnostics`, and the static matcher DSL types from `ASTMatchersInternal.h`.
- Integration role:
  - This is the glue between compile-time matcher APIs and the runtime registry in `Registry.cpp`.
  - Overload resolution, completion typing, and builder matchers (`mapAnyOf`) depend on the metadata exposed here.
- Risks:
  - Uses `reinterpret_cast<void (*)()>` to store heterogeneous matcher factory pointers and recast them inside marshallers; correctness relies on matching the chosen marshaller template to the original function signature.
  - `CHECK_ARG_TYPE` and friends are macro-based; expanding coverage beyond current arities means more template/macro complexity.
  - Completion specificity semantics are embedded in descriptor logic; changing them affects IDE/code-completion behavior, not just parsing.
- Study notes:
  - `makeMatcherAutoMarshall(...)` overloads are the main “registration compiler”: they infer descriptor type from a static matcher object/function shape.
  - `MapAnyOfBuilderDescriptor` is a notable special case: it first builds a matcher constructor from node-kind arguments, then later constructs actual matcher expressions.
