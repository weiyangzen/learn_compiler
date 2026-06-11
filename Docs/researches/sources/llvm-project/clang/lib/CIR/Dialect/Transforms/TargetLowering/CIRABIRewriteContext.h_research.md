# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/CIRABIRewriteContext.h

Source group: `group-004869-351d0234c790`
Grouped report: `Docs/researches/groups/group-004869-351d0234c790_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/CIRABIRewriteContext.h`
- Purpose: declares `cir::CIRABIRewriteContext`, CIR’s dialect-specific subclass of `mlir::abi::ABIRewriteContext`.
- Important symbols/configuration: constructor stores `mlir::ModuleOp`; overrides `rewriteFunctionDefinition`, `rewriteCallSite`, and `getDialectNamespace()` returning `"cir"`.
- Dependencies/integration: used by a higher-level calling-convention lowering driver to apply `FunctionClassification` results to CIR IR.
- Risks/study notes: header documents the current scope clearly: only pass-through/ignored ABI handling is expected here for now.
