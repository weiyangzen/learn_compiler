# Research: sources/llvm-project/clang/lib/Sema/SemaLoongArch.cpp

Source group: `group-004974-770a31ab5e86`
Grouped report: `Docs/researches/groups/group-004974-770a31ab5e86_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaLoongArch.cpp`

- **Purpose:** target-specific semantic validation for LoongArch builtins, mainly enforcing required target features and immediate-operand ranges for scalar, LSX, and LASX intrinsics.
- **Important symbols / configuration:**
  - `SemaLoongArch::CheckLoongArchBuiltinFunctionCall`: single validation entrypoint.
  - Reads per-function feature state with `ASTContext::getFunctionFeatureMap` and builtin feature requirements via `BuiltinInfo.getRequiredFeatures`.
  - Uses `Builtin::evaluateRequiredTargetFeatures` to reject unsupported builtins when used outside a function context.
  - Immediate checking is entirely table-by-switch using `SemaRef.BuiltinConstantArgRange(...)`.
- **Dependencies:** depends on `TargetInfo`, `TargetBuiltins`, `ASTContext`, `Sema`, and LLVM integer helpers (`maxUIntN`, `minIntN`, `maxIntN`). Builtin IDs come from the `LoongArch::BI__builtin_*` namespace.
- **Integration role:** this plugs into the generic builtin-call semantic path and provides architecture-specific diagnostics before IR generation / instruction selection.
- **Risks / sharp edges:**
  - Large hand-maintained switch means coverage drift is possible when new builtins are added.
  - Range rules are duplicated as literals; mistakes here become frontend acceptance/rejection bugs.
  - Feature checking only diagnoses “not in a function” cases in this visible code; that asymmetry is worth verifying against the broader builtin pipeline.
- **Study notes:** this file is intentionally narrow. Read it as a validation matrix: builtin family -> checked argument index -> legal immediate range. LSX and LASX sections mirror each other closely.
