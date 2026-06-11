# Research: sources/llvm-project/clang/lib/Analysis/BodyFarm.cpp

Source group: `group-004843-0becfb985532`
Grouped report: `Docs/researches/groups/group-004843-0becfb985532_research.md`

## `sources/llvm-project/clang/lib/Analysis/BodyFarm.cpp`
- Purpose: synthesizes small AST bodies for selected library/builtin functions and Objective-C property getters so analyses can reason about otherwise opaque calls.
- Important symbols/configuration:
  - `ASTMaker` is the core helper for constructing faux AST nodes: assignments, comparisons, compound statements, decl refs, dereferences, casts, Objective-C bool/ivar refs, returns, integer literals, and member expressions.
  - `BodyFarm::getBody(const FunctionDecl *)` memoizes per-function results in `Bodies`, dispatching to hardcoded synthesizers based on builtin ID, std namespace/name, or exact function name, then falling back to `CodeInjector`.
  - Supported function models visible here:
    - `create_std_move_forward` for `std::move`, `std::forward`, `std::forward_like`, etc.
    - `create_call_once` for `std::call_once`, modeling the flag field `__state_` or `_M_once`.
    - `create_dispatch_once` and `create_dispatch_sync` for GCD APIs.
    - `create_OSAtomicCompareAndSwap` for OSAtomic/Objective-C atomic compare-and-swap helpers.
  - `BodyFarm::getBody(const ObjCMethodDecl *)` only synthesizes implicit property getters, not setters, and caches by canonical declaration.
  - `findBackingIvar` handles readonly-property shadowing through extensions/class implementations before getter synthesis.
- Dependencies:
  - AST creation/manipulation APIs across `Expr`, `ExprCXX`, `ExprObjC`, `Decl`, `CXXInheritance`, Objective-C decls, and `NestedNameSpecifier`.
  - `CodeInjector` provides an extension point after built-in models fail.
  - `Builtins.h` and `StringSwitch` drive function selection.
- Integration role:
  - This file supplies analyzer-visible semantics for common library primitives whose real definitions are unavailable, template-heavy, compiler-built-in, or too complex to analyze directly.
  - `AnalysisDeclContext::getBody()` can substitute these bodies when synthesis is enabled, so CFG generation and path analysis can proceed on the modeled body instead of the original missing/opaque one.
  - Objective-C getter synthesis improves analysis precision for implicit property access.
- Risks:
  - Models are intentionally partial; unsupported implementations return `nullptr` rather than approximating, for example:
    - `std::call_once` rejects functors that are not lambdas.
    - `dispatch_*` requires very specific signatures.
    - compare-and-swap requires exact canonical-type agreement across old/new/pointee types.
  - The `std::call_once` model depends on private layout field names `__state_` or `_M_once`, so library layout changes will silently disable modeling.
  - Setter synthesis is skipped explicitly to avoid false negatives in retain-count analysis; this improves soundness for one checker at the cost of incomplete modeling.
  - Faux AST construction uses empty `SourceLocation`s almost everywhere, which is fine for modeling but weak for source-attributed debugging.
- Study notes:
  - Start with `BodyFarm::getBody(const FunctionDecl *)` to understand selection policy, then inspect each `create_*` function as a hand-written semantic summary.
  - `ASTMaker` is reusable infrastructure; most model logic reads as direct AST assembly of a small canonical function body.
  - The Objective-C path is more semantic than name-based: it discovers the effective property/ivar relationship and respects special cases like weak properties and synthesized C++ copy-return getters.
