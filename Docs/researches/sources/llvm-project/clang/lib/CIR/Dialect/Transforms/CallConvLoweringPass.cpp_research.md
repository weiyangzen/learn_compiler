# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/CallConvLoweringPass.cpp

Source group: `group-004868-6ae7eaa3046e`
Grouped report: `Docs/researches/groups/group-004868-6ae7eaa3046e_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/CallConvLoweringPass.cpp`
- Purpose: pass-level driver for ABI calling-convention lowering of `cir.func`, `cir.call`, and `cir.try_call`. It classifies signatures first, then delegates actual IR mutation to `CIRABIRewriteContext`.
- Important symbols: `classifyFunction` selects one of two modes: `target=test` using MLIR’s test ABI target, or `classification-attr=<name>` for test-injected classifications; `needsRewrite` detects whether any non-direct/coerced ABI rule exists; `lookupCallee` resolves direct callees through a cached `SymbolTable`.
- Dependencies/config: requires module `dlti.dl_spec`; imports `mlir/ABI/*`, notably `FunctionClassification`, `ArgClassification`, and the test target/parser. Pass options are mutually exclusive: exactly one of `target` or `classification-attr`.
- Integration role: first classifies every function without mutating IR, then builds a callee-to-callers index, then rewrites each function and all direct callers together so signatures and call sites stay mostly aligned across the outer loop.
- Error/edge handling: unresolved or indirect calls are skipped during caller indexing; afterward, if any classification actually requires rewriting, indirect calls are rejected by attempting `rewriteCallSite` with a representative rewriting classification.
- Risks: only `"test"` target is supported here, so real platform ABI behavior is deferred elsewhere; correctness depends on `CIRABIRewriteContext` handling function definitions and call sites consistently; there is an admitted temporary invalid inner window where a function signature is rewritten before all of its callers.
- Study notes: this file is orchestration, not ABI mechanics. The interesting implementation lives in `CIRABIRewriteContext`; this pass mainly enforces ordering, preconditions, and failure behavior.
