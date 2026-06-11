# Research: sources/llvm-project/clang/lib/Sema/SemaTemplateDeduction.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Sema/SemaTemplateDeduction.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaTemplateDeduction.cpp/chunk-23be15969f7d-00001-of-00002_research.md` |
| 2 | 262144-301268 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaTemplateDeduction.cpp/chunk-23be15969f7d-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-23be15969f7d-00001-of-00002`

## `sources/llvm-project/clang/lib/Sema/SemaTemplateDeduction.cpp`

Partial view of Clang Sema’s C++ template argument deduction implementation. This chunk covers the core deduction engine for type/template/non-type arguments, pack deduction, explicit argument substitution, function-call deduction, overload-set handling, `auto` deduction, return type deduction, and function template partial ordering.

**Purpose**
- Implements semantic rules for C++ template argument deduction across:
  - type matching (`DeduceTemplateArgumentsByTypeMatch`)
  - template-id matching (`DeduceTemplateSpecArguments`)
  - non-type template parameters (`DeduceNonTypeTemplateArgument`)
  - function-call deduction
  - conversion function deduction
  - partial specialization matching
  - function template partial ordering
  - placeholder / `auto` deduction
- Encodes many C++ standard rules and defect-report workarounds directly in control flow and comments.

**Important Symbols**
- `TemplateDeductionFlags`: controls deduction behavior, including qualifier ignoring, reference handling, derived-class matching, non-dependent skipping, compatible function types, and conversion-function reference handling.
- `PartialOrderingKind`: distinguishes normal deduction from partial ordering in call and non-call contexts.
- `PackFold`: controls whether parameter packs, argument packs, or both are folded during deduction.
- `NonTypeOrVarTemplateParmDecl`: wrapper over `NonTypeTemplateParmDecl` and certain `TemplateTemplateParmDecl`s used for NTTP, variable template, and concept-template deduction.
- `DeducedPack` / `PackDeductionScope`: central mechanism for saving, clearing, accumulating, merging, and validating deductions for parameter packs.
- `checkDeducedTemplateArguments`: merges two deductions for the same parameter and detects inconsistencies.
- `ConvertDeducedTemplateArguments`: converts raw deduced arguments into checked template arguments, applying defaults and handling packs.
- `FinishTemplateArgumentDeduction`: several overloads finalize deduction for function templates, partial specializations, and type-based deduction.
- `SubstituteExplicitTemplateArguments`: validates explicit template args and substitutes them into function parameter / return types.
- `DeduceAutoType`, `SubstAutoType*`, `ReplaceAutoType*`: placeholder type deduction and replacement utilities.
- `getMoreSpecializedTemplate`, `isAtLeastAsSpecializedAs`, `getMostSpecialized`: function template partial ordering and ambiguity resolution.

**Dependencies**
- Heavy Clang AST/Sema integration:
  - AST nodes: `Expr`, `QualType`, `TemplateArgument`, `FunctionProtoType`, `CXXRecordDecl`, `FunctionTemplateDecl`, `AutoType`, etc.
  - Sema services: substitution, diagnostics, constraint checking, overload resolution, return type deduction, instantiation scopes.
  - Constraint machinery: `AssociatedConstraint`, `ConstraintSatisfaction`, `CheckConstraintSatisfaction`, `IsAtLeastAsConstrained`.
- LLVM utilities:
  - `SmallVector`, `SmallBitVector`, `SmallPtrSet`, `DenseMap`, `MapVector`, `FoldingSetNodeID`, `APSInt`, `APInt`, `SaveAndRestore`.
- ABI / binary-tooling relevance is indirect: this code affects semantic identity of selected overloads, specializations, function types, calling conventions, exception specs, and template instantiations that downstream codegen/debug info depend on.

**Integration Role**
- Acts as a core Sema backend for template resolution decisions.
- Feeds overload resolution by producing function template specializations or deduction failure reasons.
- Integrates with diagnostics through `TemplateDeductionInfo`, including mismatched arguments, incomplete packs, constraints, substitution failures, and suppressed diagnostics.
- Bridges deduction and instantiation:
  - raw deductions are merged,
  - checked against template parameter constraints,
  - substituted into declarations/types,
  - then revalidated for consistency.
- Supports language-version-sensitive behavior, including C++17 forwarding references / NTTP type deduction, C++20 constraints and immediate functions, C++23 placeholder return non-deduction, and provisional C++26 partial-ordering behavior.

**Risks**
- Pack deduction is complex and stateful. `PackDeductionScope` mutates `Deduced`, tracks nested pending packs, partial substitutions, fixed expansions, deferred deductions, and mismatched arity. Small changes can affect variadic templates broadly.
- Many code paths intentionally treat contexts as non-deduced rather than failures. Changing return values between `Success`, `NonDeducedMismatch`, `Incomplete`, and `MiscellaneousDeductionFailure` can alter overload sets.
- Qualifier handling is subtle across reference parameters, conversion functions, ARC lifetimes, address spaces, arrays, and opaque dependent types.
- Several comments mark unresolved or provisional standard behavior: CWG2398, CWG2982, CWG2160, CWG1432, CWG1395, CWG2369, exception-spec deduction, and pack arity handling.
- Function type compatibility includes Clang-specific adjustments for calling convention, noreturn, exception specs, Objective-C, CUDA, OpenCL, blocks, vectors, matrices, address spaces, HLSL-related type classes, and `_BitInt`.
- `FinishTemplateArgumentDeduction` has duplicated variants; comments note deduplication is needed, increasing maintenance risk.

**Study Notes**
- Start with the deduction pipeline:
  1. compare `P` and `A` via `DeduceTemplateArgumentsByTypeMatch`
  2. merge deductions with `checkDeducedTemplateArguments`
  3. convert/check/default missing args with `ConvertDeducedTemplateArguments`
  4. substitute and validate in `FinishTemplateArgumentDeduction`
- For call deduction, read:
  - `AdjustFunctionParmAndArgTypesForDeduction`
  - `DeduceTemplateArgumentsFromCallArgument`
  - public `Sema::DeduceTemplateArguments(FunctionTemplateDecl *, ..., ArrayRef<Expr *>, ...)`
- For pack behavior, focus on `PackDeductionScope::addPacks`, `nextPackElement`, and `finish`.
- For partial ordering, follow:
  - `isAtLeastAsSpecializedAs`
  - `CheckDeductionConsistency`
  - `getMoreSpecializedTemplate`
- For `auto`, this chunk uses a synthetic one-parameter function-template model: create `TemplParam`, replace `auto` with that parameter, deduce from initializer, then substitute the final type back into the original type location.

### Chunk 2: `chunk-23be15969f7d-00002-of-00002`

## `sources/llvm-project/clang/lib/Sema/SemaTemplateDeduction.cpp`

Partial chunk covers Clang Sema logic for template partial ordering, template-template-parameter specialization checks, and marking which template parameters are used or deducible.

**Purpose**

This code implements parts of C++ template deduction machinery:

- Determines whether one class or variable template partial specialization is more specialized than another.
- Checks whether a partial specialization is more specialized than its primary template.
- Implements template-template-parameter partial ordering rules.
- Traverses types, expressions, template names, and template arguments to mark template parameters that are used, or specifically deducible.

**Important Symbols**

- `isAtLeastAsSpecializedAs(...)`: performs deduction between two template specialization types to decide “at least as specialized as”.
- `getMoreSpecialized(...)`: shared template helper for class and variable template partial specializations, including C++20 constraint tie-breaking.
- `Sema::getMoreSpecializedPartialSpecialization(...)`: overloads for class and variable template partial specializations.
- `Sema::isMoreSpecializedThanPrimary(...)`: overloads for class and variable template partial specializations.
- `Sema::isTemplateTemplateParameterAtLeastAsSpecializedAs(...)`: implements DR 150-style template-template-parameter partial ordering.
- `MarkUsedTemplateParameterVisitor`: AST visitor that records referenced template parameters at a given depth.
- `MarkUsedTemplateParameters(...)`: overloaded static helpers for `Expr`, `QualType`, `TemplateName`, `TemplateArgument`, and `NestedNameSpecifier`.
- `Sema::MarkDeducedTemplateParameters(...)`: marks deducible template parameters from a function template’s parameter types.
- `hasDeducibleTemplateParameters(...)`: checks whether a dependent type mentions any deducible template parameter.

**Dependencies and Integration**

This code is tightly integrated with Clang AST and Sema internals:

- AST types: `TemplateSpecializationType`, `TemplateTypeParmType`, `FunctionProtoType`, `PackExpansionType`, `DependentSizedArrayType`, `HLSLAttributedResourceType`, etc.
- Declarations: `ClassTemplatePartialSpecializationDecl`, `VarTemplatePartialSpecializationDecl`, `TemplateDecl`, `TemplateTemplateParmDecl`, `NonTypeTemplateParmDecl`.
- Deduction infrastructure: `TemplateDeductionInfo`, `DeducedTemplateArgument`, `DeduceTemplateArguments`, `DeduceTemplateArgumentsByTypeMatch`, `FinishTemplateArgumentDeduction`.
- Sema helpers: `SFINAETrap`, `InstantiatingTemplate`, `LocalInstantiationScope`, `CheckTemplateArgumentList`, `TemplateParameterListsAreEqual`, `IsAtLeastAsConstrained`.
- LLVM utilities: `SmallVector`, `SmallBitVector`, `ArrayRef`, `FoldingSetNodeID`.

The specialization comparison path converts class and variable template partial specializations into canonical template specialization types, then performs deduction in both directions. For C++20, if deduction ties, it considers template parameter equivalence, argument-list equality, and associated constraints.

**Notable Behavior**

- `TemplateArgumentListAreEqual` uses `TemplateArgument::Profile` instead of direct structural comparison because dependent expressions are not always handled correctly by canonicalization.
- Variable template partial specializations are compared by pretending they are class template specializations.
- C++20 constraint ordering is only used after deduction succeeds both ways and after template parameter lists and template argument lists are equivalent.
- The code explicitly notes that GCC behavior is matched by not implementing one part of `[temp.func.order]p6.2.1`.
- `OnlyDeduced` mode models non-deduced contexts: dependent template names, pack expansions before the final template argument, certain `decltype`/`typeof`/dependent-name contexts, and non-final function parameter packs are treated specially.
- Several deduction result cases are considered unreachable in specific deduction phases, which means upstream invariants are important.

**Risks**

- Partial ordering logic is fragile because it depends on exact C++ standard wording, defect reports, and implementation compatibility choices.
- The C++20 constraint tie-breaker has multiple early exits; changes to template parameter equivalence or argument profiling can alter overload/partial-specialization selection.
- `MarkUsedTemplateParameters` has many type-class cases. Adding new dependent `Type` subclasses elsewhere requires updating this logic or deductions may silently miss template parameters.
- Comments identify an incomplete FIXME around non-final function parameter packs: the code marks deduced parameters but does not track “never deduced” parameters separately.
- Several paths rely on canonical types, but dependent expressions require profile-based comparison, showing canonicalization alone is insufficient.

**Study Notes**

Read this chunk as three connected mechanisms:

1. Partial-specialization ordering:
   `getMoreSpecialized` calls deduction in both directions, applies trailing-pack tie-breaking, then optionally C++20 constraints.

2. Template-template-parameter ordering:
   `isTemplateTemplateParameterAtLeastAsSpecializedAs` builds injected argument lists, checks argument compatibility, performs deduction, then finishes conversion of deduced arguments.

3. Template-parameter usage marking:
   `MarkUsedTemplateParameters` recursively walks visible AST structures and records template parameter indices in a bit vector, with `OnlyDeduced` determining whether non-deduced contexts are skipped.
