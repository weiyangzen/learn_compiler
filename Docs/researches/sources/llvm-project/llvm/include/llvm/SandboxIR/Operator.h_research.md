# Research: sources/llvm-project/llvm/include/llvm/SandboxIR/Operator.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Operator.h`
Purpose: utility wrappers for LLVM operator traits that apply to instructions and constant expressions.

Important symbols/configuration: `Operator` is non-instantiable and only provides `classof` plus `hasPoisonGeneratingFlags`; `OverflowingBinaryOperator` exposes `nuw/nsw` queries; `FPMathOperator` exposes fast-math and FP accuracy queries.

Dependencies: depends on LLVM `Operator.h`, plus SandboxIR `Instruction`, `User`, `ConstantExpr`, `Type`.

Integration role: lets generic code query operator-level properties independent of whether the underlying value is an instruction or constant expression, mirroring LLVM’s operator utility classes.

Risks: inspection-only API. Because `classof` delegates to LLVM on `From->Val`, correctness assumes the wrapped LLVM value is still alive and accurately typed.

Study notes: useful when writing analyses that should work on both instructions and constexprs without branching on concrete SandboxIR subclasses.
