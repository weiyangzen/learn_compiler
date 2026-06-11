# Research: sources/llvm-project/clang/lib/Sema/SemaExceptionSpec.cpp

Source group: `group-004968-e1ce0ec39794`
Grouped report: `Docs/researches/groups/group-004968-e1ce0ec39794_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaExceptionSpec.cpp`

Purpose: semantic analysis for C++ exception specifications in Clang `Sema`. This file validates declared exception specs (`throw(...)`, `noexcept`, implicit specs), compares specs across redeclarations/overrides/conversions, resolves deferred specs, and computes whether AST statements/expressions can throw for `noexcept` and implicit exception-spec synthesis.

Important symbols/configuration:
- `GetUnderlyingFunction(QualType)`: strips pointer/reference/member-pointer wrappers and returns `FunctionProtoType`; reused by conversion / nested-type checks.
- `Sema::ActOnNoexceptSpec`: normalizes a parsed `noexcept(expr)` into `EST_*` plus a converted constant expression; invalid expressions are repaired to `false`.
- `Sema::CheckSpecifiedExceptionType`: enforces allowed exception-spec types, including decay rules, incomplete-type rules, rvalue-ref ban, WebAssembly reference-type rejection, and sizeless-type rejection. `LangOpts.MSVCCompat` downgrades some diagnostics.
- `Sema::ResolveExceptionSpec` / `UpdateExceptionSpec`: core deferred-resolution path for `EST_Unparsed`, `EST_Unevaluated`, `EST_Uninstantiated`; updates all redecls and notifies `ASTMutationListener`.
- `CheckEquivalentExceptionSpecImpl`: main compatibility engine for redeclarations. Handles non-throwing equivalence, `noexcept(false)` vs no-spec special-case, dependent `noexcept` structural comparison via `FoldingSetNodeID`, dynamic exception-set comparison, and operator `new` `bad_alloc` compatibility.
- `Sema::CheckEquivalentExceptionSpec`, `CheckExceptionSpecSubset`, `CheckParamExceptionSpec`, `CheckExceptionSpecCompatibility`, `CheckOverridingFunctionExceptionSpec`: higher-level policy layers for redecls, subtype/override rules, pointer/function conversions, and nested function types in parameters/returns.
- `Sema::handlerCanCatch`: models catchability/base-class access for dynamic exception-spec subset checks.
- `Sema::canCalleeThrow`, `canVarDeclThrow`, `canDynamicCastThrow`, `canTypeidThrow`, `Sema::canThrow`: throw-analysis engine over AST nodes, including constructors/destructors, `new`/`delete`, `dynamic_cast`, `typeid`, ObjC, SYCL, OpenMP/OpenACC, `if constexpr`, and try/catch structure.

Dependencies:
- AST/type system: `FunctionProtoType`, `QualType`, `TypeLoc`, record/base-class queries, `Expr`/`Stmt` subclasses.
- Semantic infrastructure: diagnostics, `RequireCompleteType`, `IsDerivedFrom`, `CheckBaseClassAccess`, `CheckConvertedConstantExpression`, delayed-check queues on `Sema`.
- Language-option gates: `CPlusPlus11`, `CPlusPlus17`, `CXXExceptions`, `MSVCCompat`, `SYCLIsDevice`, `SYCLIsHost`.
- Preprocessor/source info: libstdc++ workaround gating in `isLibstdcxxEagerExceptionSpecHack`, system-header checks, fix-it insertion locations.
- ABI/tooling-relevant behavior: exception-spec compatibility affects function types from C++17 onward, override legality, pointer conversion warnings/errors, and emitted diagnostics/fix-its.

Integration role:
- Sits on the critical path between parsing and AST finalization for function declarations and expressions involving `noexcept`.
- Bridges frontend language rules with Clang’s internal exception-spec encoding (`EST_*`, `CanThrowResult`).
- Feeds delayed semantic checks during class/template completion and implicit exception-spec evaluation.
- Supports later codegen/ABI correctness indirectly by ensuring function types and overrides carry consistent exception metadata.

Risks / subtle points:
- `CheckParamExceptionSpec` appears to use `Source->getParamType(SkipSourceFirstParameter ? 1 : 0)` inside the loop without `+ i`; if unchanged upstream, that would repeatedly compare every target parameter to only the first/second source parameter.
- Several paths intentionally approximate behavior: many AST kinds are marked `CT_Cannot` with `FIXME` comments, variably-modified types conservatively treated as throwing, and dependent nested exception-spec conversions are noted as potentially over-eager.
- Compatibility semantics are highly version-dependent: pre/post C++17 rules, MSVC extensions, builtin/system-header exceptions, and special operator `new` handling make regressions easy.
- `ResolveExceptionSpec` mutates semantic state during comparison/checking, so callers depend on deferred parsing/instantiation ordering being correct.
- The libstdc++ eager-parse hack is explicitly historical and header/version-sensitive; it is targeted, brittle compatibility code.

Study notes:
- Read this file in three passes: declaration validation (`ActOnNoexceptSpec`, `CheckSpecifiedExceptionType`), cross-declaration compatibility (`CheckEquivalentExceptionSpecImpl`, subset/override helpers), then throw inference (`canThrow` family).
- Track `ExceptionSpecificationType` and `CanThrowResult` separately: one is syntax/type metadata, the other is behavioral analysis.
- Pay attention to where Clang treats exception specs as part of the type system only in C++17+, versus older “compatibility” rules layered outside type identity.
- The large `canThrow` switch doubles as an inventory of AST constructs that affect `noexcept` evaluation and implicit destructor/constructor exception-spec computation.
