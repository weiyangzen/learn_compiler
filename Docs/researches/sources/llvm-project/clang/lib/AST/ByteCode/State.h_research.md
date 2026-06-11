# Research: sources/llvm-project/clang/lib/AST/ByteCode/State.h

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/State.h`
Declares the abstract semantic/evaluation context beneath the interpreter. It defines access and subobject-check enums, `EvaluationMode`, diagnostic APIs, continuation-policy helpers, and the abstract frame/step interfaces that a concrete state must implement.

Important symbols are `AccessKinds`, `CheckSubobjectKind`, `EvaluationMode`, `FFDiag`, `CCEDiag`, `noteSideEffect`, `noteUndefinedBehavior`, and the context flags `InConstantContext`, `CheckingPotentialConstantExpression`, `CheckingForUndefinedBehavior`, and `EvalMode`. Dependencies are AST context/diagnostic facilities and `Expr::EvalStatus`.

Integration role: this is the shared policy layer between the AST evaluator world and the bytecode VM. Risks/study notes: behavior depends on a combination of mode and flags rather than one state enum, so correctness requires callers to set a coherent configuration.
