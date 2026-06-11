# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/CIRABIRewriteContext.cpp

Source group: `group-004869-351d0234c790`
Grouped report: `Docs/researches/groups/group-004869-351d0234c790_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/CIRABIRewriteContext.cpp`
- Purpose: defines CIR’s implementation of generic ABI rewrite hooks, currently limited to `ArgKind::Direct` and `ArgKind::Ignore`, for rewriting `cir.func` definitions and `cir.call` sites to match ABI classification.
- Important symbols/configuration: `needsRewrite`, `ignoredArgIndices`, `buildNewArgTypes`, `computeNewReturnType`, `createIgnoredValue`, plus the main methods `rewriteFunctionDefinition` and `rewriteCallSite`; ignored values are replaced with typed `cir.poison` constants instead of synthetic storage.
- Dependencies/integration: consumes `mlir::abi::FunctionClassification` and rewrites CIR ops with `OpBuilder`; it assumes CIR’s single-result function model and interacts with `arg_attrs` bookkeeping.
- Risks: many ABI classes are explicit hard failures (`Expand`, `Extend`, `Indirect`, coerced `Direct`, variadics, indirect calls, `TryCallOp`), so the current implementation is intentionally incomplete; result poisoning preserves type-correct IR but can hide unexpected body uses until later.
- Study notes: the key design choice is “fail loudly for unsupported ABI classes instead of emitting wrong IR”; another useful detail is that ignored arguments/results are removed at the ABI boundary but surviving IR uses get poison replacements to keep the IR well-formed.
