# Research: sources/llvm-project/clang/include/clang/Sema/EnterExpressionEvaluationContext.h

Source group: `group-004809-683868b96596`
Grouped report: `Docs/researches/groups/group-004809-683868b96596_research.md`

## `sources/llvm-project/clang/include/clang/Sema/EnterExpressionEvaluationContext.h`
- Purpose: RAII wrappers for pushing/popping `Sema` expression-evaluation contexts.
- Important symbols: `EnterExpressionEvaluationContext` handles general contexts, lambda-context reuse, and the special `InitList` mode that converts unevaluated braced-init-lists into `UnevaluatedList` in C++11+ for narrowing/constexpr checks. `EnterExpressionEvaluationContextForFunction` does the same for function bodies.
- Dependencies/configuration: directly depends on `Sema` APIs and `ExpressionEvaluationContextRecord::ExpressionKind`.
- Integration role: used around parse/Sema actions to enforce correct constant-evaluation, unevaluated operand, immediate invocation, or function-body behavior, with guaranteed stack restoration on scope exit.
- Risks: correctness depends on balanced push/pop; the RAII wrapper prevents most bugs, but the `ShouldEnter` flag and special init-list behavior mean callers must choose the right constructor. Semantics are language-mode dependent (`CPlusPlus11`).
- Study notes: the init-list constructor is the subtle part; it preserves narrowing checks even inside unevaluated contexts.
