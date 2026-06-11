# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/CIRCanonicalize.cpp

Source group: `group-004867-cde25a9c8690`
Grouped report: `Docs/researches/groups/group-004867-cde25a9c8690_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/CIRCanonicalize.cpp`
- Defines a dedicated CIR canonicalization pass that applies CIR op canonicalization/folding patterns without using the generic MLIR canonicalizer directly.
- Important symbols:
  - `CIRCanonicalizePass::runOnOperation()` builds a `RewritePatternSet`, collects canonicalization patterns from all registered CIR ops, then greedily rewrites a selected op list.
  - The explicit op filter includes control flow, arithmetic, casts, scopes, vectors, complex ops, bit ops, constants, and `CleanupScopeOp`.
- Dependencies are MLIR rewrite infrastructure, `PassDetail.h`, CIR dialect/passes, and `MissingFeatures`.
- Integration role: local cleanup pass for CIR IR, positioned as less aggressive/more controllable than the generic `CanonicalizerPass`.
- Risks:
  - The pass depends on a hardcoded whitelist of ops to visit; new foldable ops need explicit inclusion here to benefit.
  - Comments note a deliberate tradeoff against overly aggressive canonicalization for static-analysis/diagnostic use cases.
- Study notes:
  - This pass mostly activates fold/canonicalization code defined in `CIRDialect.cpp` and generated op classes rather than adding much logic of its own.
