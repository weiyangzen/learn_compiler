# Research: sources/llvm-project/flang/lib/Semantics/expression.cpp

## Purpose

`expression.cpp` implements most of Flang's semantic analysis for Fortran expressions. It converts parser nodes into typed `evaluate::Expr<SomeType>` trees, folds constants, repairs ambiguous parse-tree forms, checks Fortran semantic constraints, resolves procedure calls and generic interfaces, and records typed results back onto parse-tree nodes.

The file is also the bridge between `lib/Semantics` symbols/scopes and `lib/Evaluate` expression IR. It lives mostly in `Fortran::evaluate` because expression construction, dynamic types, shapes, procedure references, and folding are tightly coupled with evaluate data structures. The final section re-enters `Fortran::semantics` to expose `AnalyzeKindSelector`, note used symbols, and drive expression checking over whole parse programs.

## Important APIs and Data Structures

- `MaybeExpr` is the local alias for `std::optional<Expr<SomeType>>`; nearly every analysis routine returns it to represent a typed expression or error recovery.
- `DynamicTypeWithLength` extends `DynamicType` with an optional character `length`. It is used by `AnalyzeTypeSpec()` and array constructors to preserve explicit or inferred character length information.
- `ExpressionAnalyzer` methods are the primary API surface. Important groups include:
  - `Analyze(...)` overloads for parser literals, names, designators, substrings, array constructors, structure constructors, function references, call statements, assignments, operators, selectors, allocate/pointer objects, and whole expressions.
  - `Designate()`, `CompleteSubscripts()`, `ApplySubscripts()`, `CreateComponent()`, and `CheckDataRef()` for data-reference construction and validation.
  - `ResolveGeneric()`, `GetCalleeAndArguments()`, `AnalyzeProcedureComponentRef()`, `CheckCall()`, and `MakeFunctionRef()` for callable resolution and typed procedure references.
  - `AnalyzeChevrons()` for CUDA kernel launch argument analysis.
  - `AnalyzeKindSelector()`, `CheckIntrinsicKind()`, `CheckIntrinsicSize()`, and `EnforceTypeConstraint()` for kind/type constraints.
- `ArgumentAnalyzer` is a helper class for operands, actual arguments, assignments, and user-defined operators. It stores `ActualArguments`, tracks fatal analysis errors, supports intrinsic/operator checks, finds defined operators and assignments, converts BOZ operands, checks shape conformance, and reports type/rank diagnostics.
- `ArrayConstructorContext` accumulates array constructor values, determines or enforces constructor type, handles BOZ values, character length inference, nested/implied-DO constructors, and constant implied-DO unrolling when needed.
- `CudaMatchingDistance` models CUDA generic-resolution preferences for host/device/managed/unified/use-device actual and dummy arguments.
- Typed expression structures used throughout include `DataRef`, `ArrayRef`, `CoarrayRef`, `Component`, `Designator<T>`, `ProcedureDesignator`, `ProcedureRef`, `Assignment`, `StructureConstructor`, `ArrayConstructor<T>`, `TypeParamInquiry`, `Substring`, `ComplexPart`, `ConditionalExpr<T>`, `ActualArgument`, `SpecificCall`, and `characteristics::Procedure`.

## Control Flow

Top-level expression analysis usually enters through `ExpressionAnalyzer::Analyze(const parser::Expr &)`. If saved typed expressions are enabled, the analyzer first reuses `expr.typedExpr` or calls `IterativelyAnalyzeSubexpressions()` to bottom-up analyze deep unary/binary expression trees without recursive stack growth. Otherwise `ExprOrVariable()` dispatches to the relevant `Analyze()` overload, folds the result, and stores it back into the parse tree with `SetExpr()`.

Designators flow through `Analyze(const parser::Designator &)`, which first fixes substring-related misparses. It then analyzes the underlying designator, extracts a `DataRef` when possible, checks rank and abstract-polymorphic restrictions, and applies coindexed-object constraints for polymorphic or derived types. `Designate()` wraps valid data references as typed `Designator<>` expressions or procedure designators, while `CompleteSubscripts()` and `ApplySubscripts()` validate rank, assumed-size final bounds, folded subscripts, and constant bounds.

Literal analysis is split by kind. Integer and unsigned literals use `IntLiteralConstant()` with type visitors and feature warnings for large/default-kind literals. Reals are parsed with target rounding mode and exponent-letter/kind rules. Character literals decode by kind, logical literals search enabled logical kinds, BOZ literals remain typeless until context converts them, and complex literals are built by `AnalyzeComplex()`.

Array constructors are handled by `ArrayConstructorContext`. `Analyze(const parser::ArrayConstructor &)` builds a context from the optional type spec, adds every constructor item, then converts the collected `ArrayConstructorValues<SomeType>` to a typed array constructor. The context infers element type when no explicit type appears, enforces explicit type conversions when present, preserves character lengths, processes triplet shorthand as implied DO, and may unroll constant implied-DO loops if the first pass produced messages that depend on the loop index being constant.

Structure constructors are first parsed into `ComponentSpec` records by analyzing each component expression. `CheckStructureConstructor()` then resolves the effective derived type, handles parameterized derived type instantiation context, walks ordered components including parent components, checks duplicate/conflicting component initialization, accessibility, pointer/allocatable/NULL rules, pure-procedure restrictions, implicit conversions, shape conformance, and default initialization of omitted components.

Procedure calls start with `ArgumentAnalyzer`, which turns parsed actuals into `ActualArgument` values and records keywords, alternate returns, `%VAL`, and `%REF`. `GetCalleeAndArguments()` resolves names or procedure component references. `ResolveGeneric()` tests explicit intrinsics, generic specifics, CUDA matching distance, elemental versus non-elemental priority, parent derived type generics, structure-constructor fallback, and outer-scope generics. `MakeFunctionRef()` characterizes and checks the call before returning a typed function reference, while `Analyze(const parser::CallStmt &)` stores a typed `ProcedureRef` on a valid call statement.

Operators are implemented with small helpers around `ArgumentAnalyzer`. Numeric, relational, logical, concatenation, and unary operations first test intrinsic validity, perform NULL/assumed-rank/conformance checks, and construct intrinsic evaluate nodes. If intrinsic matching fails, they try defined operators, including type-bound operators and CUDA device-data overrides.

Assignments use `ArgumentAnalyzer` on the left and right operands. Intrinsic assignment checks defined assignment first, then applies NULL, assumed-rank, polymorphic allocatable, coarray, BOZ, conversion, and conformance rules before storing an `Assignment`. Pointer assignment separately analyzes optional bounds remapping/spec lists and records them on the assignment.

The final `Fortran::semantics::ExprChecker` section walks larger parse-tree contexts. It marks DATA statement objects, manages DATA implied-DO indices, downgrades dead-code `ErrorUnlessDeadCode` diagnostics in compile-time-known `IF` branches, and returns success based on `SemanticsContext::AnyFatalError()`.

## Dependencies

- Local semantics headers: `check-call.h`, `pointer-assignment.h`, `resolve-names-utils.h`, and `resolve-names.h` provide call checking, pointer assignment helpers, name resolution, and symbol utilities.
- Public Flang semantics headers: `flang/Semantics/expression.h`, `scope.h`, `semantics.h`, `symbol.h`, and `tools.h` supply `ExpressionAnalyzer`, `ExprChecker`, scopes, symbols, diagnostics, and semantic predicates.
- Evaluate headers: `flang/Evaluate/common.h`, `fold.h`, and `tools.h` provide expression IR, folding, dynamic type/shape queries, conversions, operator construction, procedure characteristics, and designator utilities.
- Parser headers: `characters.h`, `dump-parse-tree.h`, `parse-tree-visitor.h`, and `parse-tree.h` supply parse node definitions, parse-tree mutation helpers, source locations, walkers, and debug dumps.
- Common/support headers: `flang/Common/idioms.h`, `type-kinds.h`, `flang/Support/Fortran.h`, and `llvm/Support/raw_ostream.h` support visitors, type categories/kinds, Fortran feature metadata, and diagnostic dumping.
- Standard library dependencies include algorithms, function wrappers, optionals, sets, and vectors.

## Integration Points

- Name resolution is assumed to have populated parser `Name::symbol`, `TypeSpec::declTypeSpec`, `DerivedTypeSpec::derivedTypeSpec`, and special `MiscDetails`. The analyzer mutates some parse-tree nodes after resolving ambiguous syntax, such as function references that are really array references, structure constructors, or substrings.
- The file writes typed semantic results back to parse nodes through `SetExpr()`, `ResetExpr()`, `typedCall`, and `typedAssignment`. Later semantic checks, folding, lowering, and code generation consume these typed wrappers.
- Diagnostics integrate through `SemanticsContext`, `ContextualMessages`, `Say`, `Warn`, `AttachDeclaration`, usage warnings, portability warnings, `ErrorUnlessDeadCode`, and `_todo_` messages.
- Intrinsic resolution is delegated to `context_.intrinsics().Probe()` and specific intrinsic metadata. Generic procedure resolution uses `characteristics::Procedure::Characterize()`, `CheckInterfaceForGeneric()`, and `CheckExplicitInterface()`.
- Folding and target settings come from `FoldingContext`, including target characteristics, enabled intrinsic kinds, rounding mode, byte order, implied-DO state, and PDT instantiation state.
- CUDA and OpenACC-related semantics are integrated through language features, CUDA data attributes on symbols, kernel launch chevrons, device subprogram attributes, and `host_data use_device` matching.
- Derived-type integration includes parent component traversal, type-bound procedure pass-argument insertion, generic binding overrides, PDT parameter reevaluation, accessibility checks, default component initialization, and pure-procedure restrictions.
- The semantics namespace wrapper `AnalyzeKindSelector()` exposes kind-selector analysis to other semantic passes, while `NoteUsedSymbols()` records symbol use based on evaluate expression trees.

## Risks

- The file relies on previously resolved symbols and parser annotations. Missing or stale symbols can produce recovery paths, internal diagnostics, or incorrect parse-tree rewrites.
- Several routines intentionally mutate parse trees through `const_cast` to repair ambiguous Fortran syntax. These rewrites must stay synchronized with saved typed expressions, which is why some paths disable reuse with `DoNotUseSavedTypedExprs()`.
- Generic resolution is order- and priority-sensitive: explicit intrinsics, non-elemental specifics, elemental specifics, type-bound procedures, parent bindings, CUDA matching distance, and structure-constructor fallback all interact. Small changes can cause ambiguity regressions.
- BOZ and NULL are typeless/context-sensitive values. They are accepted in narrow contexts and converted later, so incorrectly broadening or narrowing their acceptance can affect literals, operators, assignments, constructors, and calls.
- Shape and rank diagnostics often depend on folding. Unknown shape paths sometimes allow recovery, while known mismatches are fatal; changing fold timing can alter diagnostics.
- Character length inference in array constructors has special handling for implied-DO variables and constant expressions. Folding away an implied-DO too early can leave dangling index references.
- Procedure component calls with pass arguments, `NOPASS`, polymorphic bases, coindexed bases, inaccessible overrides, and compile-time binding resolution are subtle and standard-constrained.
- Recursion handling, specification-expression forward references, pure-procedure restrictions, and assumed-size/assumed-rank exceptions are context-sensitive and can regress if analyzer state flags are not restored correctly.
- CUDA overload selection and launch checking depend on language feature flags and symbol attributes; host/device matching changes can silently alter selected procedures.

## Test and Build Signals

- Build signals include compile-time coverage of a large visitor/template surface: `common::SearchTypes`, `common::visit`, typed wrappers, `CHECK`, `DIE`, and `CRASH_NO_CASE` assertions should catch impossible alternatives during tests.
- Semantic regression tests should exercise expression folding, literal kind diagnostics, invalid intrinsic kinds/sizes, BOZ conversions, NULL contexts, assumed-size whole array restrictions, rank/shape conformance, substring bound checks, subscript/cosubscript bound diagnostics, and DATA implied-DO behavior.
- Constructor tests should cover explicit and inferred array constructor types, mixed character lengths, BOZ array elements, empty or constant implied-DO loops, abstract/unlimited polymorphic values, structure constructor component conflicts, parent components, pointer/allocatable components, and omitted defaults.
- Call-resolution tests should cover explicit intrinsics with declared types, generic ambiguity, elemental versus non-elemental priority, type-bound pass arguments, inaccessible bindings, procedure pointers, implicit external interface consistency, alternate returns, `%VAL`/`%REF`, and misparsed structure constructors.
- Operator and assignment tests should cover intrinsic versus defined operator fallback, type-bound operators, logical/integer extension warnings, BOZ relational/numeric operands, polymorphic allocatable assignment, coarray restrictions, WHERE elemental defined assignment, and pointer assignment bounds.
- CUDA-specific tests should cover chevron launch validation, kernel versus non-kernel calls, `BIND(C)` launch behavior, device/managed/unified/use-device generic matching distance, and device-defined operator overrides.
- Dead-code diagnostic handling can be validated with compile-time-known `IF` constructs where bad values in inactive branches should be downgraded according to `BadValueInDeadCode` warning behavior.
