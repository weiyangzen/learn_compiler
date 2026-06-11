# Research: sources/llvm-project/clang/lib/Sema/SemaTypeTraits.cpp

Source group: `group-004984-daff855ff9ce`
Grouped report: `Docs/researches/groups/group-004984-daff855ff9ce_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaTypeTraits.cpp`
Purpose: central semantic implementation for Clang’s builtin and standard-adjacent type traits, including evaluation, completeness checks, diagnostics, and newer C++26 relocation/property logic.

- Important symbols/configuration:
  - `LookupSpecialMemberFromXValue`, `hasSuitableConstructorForRelocation`, `hasSuitableMoveAssignmentOperatorForRelocation`, `IsDefaultMovable`, `IsEligibleForTrivialRelocation` implement C++26-style relocation/default-movable rules via overload resolution against xvalue arguments.
  - `Sema::CheckCXX2CRelocatable`, `Sema::IsCXXTriviallyRelocatableType(...)` cache and expose relocation facts through `ASTContext::CXXRecordDeclRelocationInfo`.
  - `CheckUnaryTypeTraitTypeCompleteness` is the policy gate for which traits require complete types, with explicit handling for standard rules, GCC compatibility, and HLSL-only traits.
  - `EvaluateUnaryTypeTrait`, `EvaluateBinaryTypeTrait`, `EvaluateBooleanTypeTrait`, `EvaluateSizeTTypeTrait` are the main evaluators for unary/binary/constructibility/`size_t` traits.
  - `DiagnoseBuiltinDeprecation` maps deprecated builtins to modern replacements.
  - `DiagnoseTypeTraitDetails` plus `ExtractTypeTraitFromExpression` produce reasoned follow-up diagnostics for failed traits, including support for builtin traits and some `std::is_*` shapes.
- Dependencies:
  - Heavy use of `Sema`, `ASTContext`, `QualType`, `TypeTraitExpr`, overload resolution helpers, initialization sequencing, and exception-spec resolution.
  - HLSL hooks through `SemaHLSL.h` for `UTT_IsIntangibleType`, typed resource compatibility, constant-buffer compatibility, and scalarized layout compatibility.
  - Objective-C lifetime semantics and pointer-auth queries affect scalar, destruction, assignability, and relocatability decisions.
- Integration role:
  - This file sits on the semantic boundary between parser-produced trait syntax and AST constant expressions.
  - It also feeds richer diagnostics for failed concept/trait-style checks by reconstructing why a trait was false.
  - The relocation/equality-comparability pieces encode language evolution and ABI-relevant object-property rules in one place.
- Risks:
  - Behavior is intentionally mixed between standard wording, GCC/MSVC/Embarcadero compatibility, and Clang extensions; small edits can silently change library portability.
  - Many paths simulate overload resolution or initialization in unevaluated/SFINAE contexts; subtle changes in lookup or exception-spec handling can cause false positives/negatives.
  - Relocation and equality-comparison logic depend on cached AST facts and recursive record traversal; invalidation/canonicalization mistakes would be hard to spot.
  - Diagnostics are policy-rich and duplicated across several trait-specific helpers, so consistency regressions are possible.
- Study notes:
  - Read in layers: completeness gating first, then unary/binary evaluators, then trait-detail diagnostics.
  - The relocation path is the most novel part: it relies on actual overload selection rather than only triviality flags.
  - The constructibility/assignability traits are implemented by building invented expressions and `InitializationSequence`s, which is the core semantic pattern reused across several traits.
