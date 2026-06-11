# Research: sources/llvm-project/clang/lib/Sema/SemaTemplate.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Sema/SemaTemplate.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaTemplate.cpp/chunk-9bad8050a88a-00001-of-00002_research.md` |
| 2 | 262144-486903 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaTemplate.cpp/chunk-9bad8050a88a-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9bad8050a88a-00001-of-00002`

## `sources/llvm-project/clang/lib/Sema/SemaTemplate.cpp`

Partial view of Clang’s C++ template semantic analysis implementation. This chunk covers template-name lookup, template parameter creation/checking, constraints/concepts attachment, template-id type construction, builtin template handling, class and variable template specialization setup, default template argument substitution, and template argument list validation.

Purpose:
- Implements core `Sema` operations for C++ templates: recognizing template names, validating template parameters and arguments, constructing template specialization types/expressions, diagnosing invalid template usage, and managing specialization declarations.
- Bridges parser-facing representations such as `ParsedTemplateArgument`, `TemplateIdAnnotation`, `CXXScopeSpec`, and `ASTTemplateArgsPtr` into semantic AST structures such as `TemplateArgumentLoc`, `TemplateArgumentListInfo`, `TemplateSpecializationType`, `ConceptSpecializationExpr`, and specialization decls.

Important symbols and logic:
- Template lookup/name classification:
  - `getTemplateParamsRange`
  - `Sema::getTemplateDepth`
  - `Sema::getAsTemplateNameDecl`
  - `Sema::LookupTemplateName`
  - `Sema::isTemplateName`
  - `Sema::ActOnTemplateName`
  - Handles injected-class-names, dependent scopes, `template` keyword diagnostics, assumed template names, typo correction, function templates, variable templates, concepts, and builtin pack-producing templates.
- Template parameter construction:
  - `ActOnTypeParameter`
  - `ActOnNonTypeTemplateParameter`
  - `ActOnTemplateTemplateParameter`
  - `ActOnTemplateParameterList`
  - Checks shadowing, parameter packs, default arguments, valid declaration specifiers, constrained placeholders, and C++20 structural NTTP requirements.
- Constraints and concepts:
  - `CheckTypeConstraint`
  - `BuildTypeConstraint`
  - `AttachTypeConstraint`
  - `formImmediatelyDeclaredConstraint`
  - `CheckConceptTemplateId`
  - `ConstraintExpressionDependsOnEnclosingTemplate`
  - Builds concept references and immediately-declared constraints, including fold expressions for constrained packs.
- Template argument processing:
  - `translateTemplateArgument`
  - `translateTemplateArguments`
  - `makeTemplateArgumentListInfo`
  - `CheckTemplateTypeArgument`
  - `CheckTemplateArgument`
  - `CheckTemplateArgumentList`
  - Converts parser arguments, validates type/non-type/template-template arguments, handles default argument substitution, packs, canonical/sugared converted arguments, and constraint satisfaction.
- Template-id type construction:
  - `CheckTemplateIdType`
  - `ActOnTemplateIdType`
  - `ActOnTagTemplateIdType`
  - Handles alias templates, class template specializations, dependent specializations, current instantiation canonicalization, builtin templates, and diagnostics for non-type template use in type contexts.
- Builtin template support:
  - `checkBuiltinTemplateIdType`
  - `builtinCommonTypeImpl`
  - Supports visible builtin kinds:
    - `__make_integer_seq`
    - `__type_pack_element`
    - `__builtin_common_type`
    - `__hlsl_spirv_type`
    - `__builtin_dedup_pack`
  - Includes HLSL/SPIR-V operand validation via `checkHLSLSpirvTypeOperand`.
- Specializations:
  - `CheckClassTemplate`
  - `ActOnVarTemplateSpecialization`
  - `CheckVarTemplateId`
  - `CheckTemplatePartialSpecialization`
  - `CheckDeductionGuideTemplate`
  - Handles redeclarations, friend templates, partial specialization ordering/deducibility, explicit specialization timing, and variable template instantiation.
- Diagnostics helpers:
  - `DiagnoseUnknownTemplateName`
  - `diagnoseExprIntendedAsTemplateName`
  - `DiagnoseUninstantiableTemplate`
  - `DiagnoseTemplateParameterShadow`
  - `diagnoseMissingTemplateArguments`
  - `findFailedBooleanCondition`
  - Includes targeted recovery/fix-it behavior for missing `template`, missing `typename`, invalid default args, invalid NTTP types, specialization-after-instantiation, and failed `enable_if_t` conditions.

Dependencies:
- Heavy integration with Clang AST, Sema, diagnostics, lookup, overload, template deduction, concepts, type system, and source-location infrastructure.
- Includes notable dependencies:
  - `clang/AST/*` for declarations, expressions, types, concepts, template names.
  - `clang/Sema/*` for scope, lookup, overload, initialization, deduction, CUDA, parsed templates.
  - LLVM ADTs and support utilities such as `SmallBitVector`, `StringExtras`, `Casting`, `SaveAndRestore`.
- Uses `TreeTransform.h` and many internal `Sema` facilities such as `ContextRAII`, `LocalInstantiationScope`, `InstantiatingTemplate`, `SFINAETrap`, `EnterExpressionEvaluationContext`, `LookupResult`, and `TemplateDeductionInfo`.

Integration role:
- This file is a central implementation unit behind parser actions for C++ template syntax.
- It creates AST nodes consumed by later semantic phases and instantiation logic.
- It coordinates lookup, diagnostics, template argument conversion, constraint checking, and declaration creation.
- It also participates in ABI/binary-tooling-relevant behavior indirectly by determining canonical template specialization types, specialization declarations, structural NTTP validity, and HLSL SPIR-V inline type construction.

Risks and sharp edges visible in this chunk:
- Several FIXME comments indicate known semantic gaps:
  - Template lookup into vector and Objective-C object/interface types.
  - Ambiguous C++03 member template lookup recovery.
  - Concept/canonicalization issues around `DependentDecltypeType`.
  - Incomplete handling of friend template defaults and dependent friend declarations.
  - Builtin template pack expansion unsupported in some contexts.
- Many paths perform recovery after diagnostics; downstream code may see synthesized or invalid declarations/types.
- Template argument validation maintains both sugared and canonical converted forms; mismatches here can affect canonical type identity and specialization lookup.
- Default template arguments are merged across declarations/modules, with reachability and module ownership affecting diagnostics.
- Partial specialization checking depends on deduction and ordering; ambiguous or non-deducible cases are diagnosed but may still leave declarations in AST form.
- `IsLibstdcxxStdFormatKind` is a targeted compatibility workaround for libstdc++ 15.1 `std::format_kind`, gated by preprocessor library-version detection.

Study notes:
- Read `LookupTemplateName`, `isTemplateName`, and `ActOnTemplateName` together; they define how parser ambiguity around `<` becomes semantic template recognition.
- Read `CheckTemplateArgumentList` after the individual `CheckTemplateArgument` overload logic; it is the main driver for arity, packs, defaults, canonicalization, and constraints.
- `CheckTemplateIdType` is the main type-building path and is where alias templates, builtin templates, dependent specializations, and class template specializations diverge.
- Constraint handling is split between parsing-time attachment to template parameters and use-time concept specialization checking.
- Variable template logic mirrors class template specialization concepts but has its own partial specialization matching and instantiation path.

### Chunk 2: `chunk-9bad8050a88a-00002-of-00002`

## `sources/llvm-project/clang/lib/Sema/SemaTemplate.cpp`

Partial view of Clang semantic analysis for C++ templates, focused on template argument checking, specialization rules, explicit instantiation, typename handling, concept definitions, and module visibility checks.

**Purpose**
This chunk implements major `Sema` routines for validating and building template-related AST state: type and non-type template arguments, template-template arguments, partial/explicit specializations, explicit instantiations, concept declarations, dependent typename/tag types, and reconstruction of dependent types in the current instantiation.

**Important Symbols**
- `Sema::CheckTemplateArgument(TypeSourceInfo *)`: rejects variably modified and overload pseudo-types; warns/errors for local or unnamed types in template arguments.
- `isNullPointerValueTemplateArgument`: evaluates whether an expression is a valid null pointer/member-pointer template argument, including diagnostics and fix-its for untyped null constants.
- `Sema::CheckTemplateArgument(NamedDecl *, QualType, Expr *, ...)`: central non-type template argument checker. Handles deduced `auto` NTTPs, dependent arguments, class-type NTTPs, C++17 converted constant expressions, pre-C++17 integral/pointer/reference/member-pointer rules, overload resolution, and canonical/sugared `TemplateArgument` construction.
- `CheckTemplateArgumentAddressOfObjectOrFunction`: validates declaration-address NTTPs, linkage, object/function/member restrictions, MS extension behavior, reference/pointer compatibility, and marks referenced declarations.
- `CheckTemplateArgumentPointerToMember`: validates `&Class::member`, null member pointers, dependent substitutions, and member-pointer conversions.
- `Sema::CheckTemplateTemplateArgument` / `CheckDeclCompatibleWithTemplateTemplate`: validate template-template parameter kind compatibility and specialization/constraint matching.
- `Sema::TemplateParameterListsAreEqual` and `MatchTemplateParameterKind`: compare template parameter lists, packs, NTTP types, nested template parameters, constraints, and requires clauses.
- `Sema::ActOnClassTemplateSpecialization`: builds explicit or partial class template specialization declarations, checks scope, arguments, defaults, redefinitions, attributes, and friend handling.
- `Sema::ActOnExplicitInstantiation` overloads: handle explicit instantiation for class templates, member classes, functions, static data members, and variable templates.
- `Sema::CheckFunctionTemplateSpecialization`, `CheckMemberSpecialization`, `CheckSpecializationInstantiationRedecl`: enforce specialization matching and ordering against prior implicit/explicit instantiations.
- `Sema::ActOnStartConceptDefinition`, `ActOnFinishConceptDefinition`, `CheckConceptRedefinition`: create and validate concepts.
- `Sema::ActOnTypenameType`, `CheckTypenameType`, `ActOnDependentTag`: build dependent and resolved type forms from typename/tag syntax.
- `CurrentInstantiationRebuilder`: `TreeTransform` helper used by `RebuildTypeInCurrentInstantiation`, `RebuildExprInCurrentInstantiation`, and related functions.
- `ExplicitSpecializationVisibilityChecker`: module-aware visibility/reachability checks for explicit and partial specializations.

**Dependencies**
This code is tightly coupled to Clang AST and Sema infrastructure:
- AST types/declarations: `TemplateArgument`, `TemplateParameterList`, `TemplateDecl`, `ClassTemplateSpecializationDecl`, `FunctionDecl`, `VarDecl`, `ConceptDecl`, `CXXRecordDecl`, `NonTypeTemplateParmDecl`.
- Expression/type machinery: `Expr`, `QualType`, `TypeSourceInfo`, `APValue`, `APSInt`, `NestedNameSpecifier`, `TypeLocBuilder`.
- Semantic helpers: overload resolution, template deduction, constraint comparison, initialization, constant evaluation, linkage checks, attribute processing, module visibility.
- Diagnostics: extensive use of `Diag`, `NoteTemplateParameterLocation`, `FixItHint`, and compatibility diagnostics.

**Integration Role**
This is a core semantic gate between parsed template syntax and valid Clang AST representation. It converts parser-level template arguments and declarations into canonical semantic forms, diagnoses standard violations and extensions, updates specialization kind state, triggers instantiation, and records explicit-instantiation syntax for downstream consumers. CodeGen, AST serialization, diagnostics, modules, and tooling all rely on the correctness of the `TemplateArgument` and specialization state produced here.

**Risks**
- Many paths mutate existing AST declarations, often with FIXME notes about missing AST mutation listener notifications. This is risky for modules, serialization, and incremental consumers.
- Specialization ordering is subtle: incorrect `TSK_*` transitions can silently change whether code is instantiated, ignored, or diagnosed.
- C++ standard-version branching is dense, especially around C++11 null pointer arguments, C++17 converted constant expressions, C++20 constraints/subobjects, and C++23 exception specifications.
- ABI/platform behavior differs for Microsoft ABI, MinGW/Cygwin, DLL import/export, CUDA target attributes, and HLSL packing.
- Some comments explicitly identify incomplete areas: pointer-to-member conversions lacking retained cast paths, matrix template argument lowering unsupported, dependent template name handling FIXME, and constraint/exception-spec edge cases.
- Diagnostics and recovery often continue after errors by constructing dependent or fallback AST nodes; changes here can affect later diagnostic quality or crash resistance.

**Study Notes**
- Start with `Sema::CheckTemplateArgument(...)` for NTTP behavior; it branches by standard mode and parameter type.
- Track both `SugaredConverted` and `CanonicalConverted`: callers need source-preserving and canonical template argument forms.
- For explicit specialization/instantiation, follow the sequence: lookup/match target, validate scope, compare against previous specialization kind, mutate/create declaration, then instantiate or record syntax.
- `CheckSpecializationInstantiationRedecl` is the central policy table for legal transitions among implicit instantiation, explicit specialization, explicit instantiation declaration, and explicit instantiation definition.
- Constraint handling appears in multiple layers: template-template parameter matching, parameter-list equivalence, concepts, member specialization overload selection, and requires-clause comparison.
- Module visibility checks are separated into `checkSpecializationVisibility` and `checkSpecializationReachability`, selected based on language/module mode.
