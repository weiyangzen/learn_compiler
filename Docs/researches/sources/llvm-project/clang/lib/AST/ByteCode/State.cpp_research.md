# Research: sources/llvm-project/clang/lib/AST/ByteCode/State.cpp

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/State.cpp`
Implements the generic evaluation/diagnostic policy engine shared beneath the bytecode interpreter. It handles fold-failure diagnostics, constant-expression diagnostics, note attachment, call-stack rendering, and “keep evaluating after failure/side effect/UB” policy.

Important symbols are the `FFDiag`/`CCEDiag` overloads, `Note`, `addNotes`, `diag`, `addCallStack`, `hasPriorDiagnostic`, and the `keepEvaluatingAfter*` helpers. Dependencies are `Frame`, `Program`, AST diagnostics, and the abstract `State` interface.

Integration role: interpreter code reports nearly all semantic failures through this class. Risks/study notes: diagnostic suppression depends on `EvalMode`, prior diagnostics, active-diagnostic flags, and backtrace limits together, so user-visible behavior can change from seemingly small control-flow changes.
