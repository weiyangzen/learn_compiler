# Research: sources/llvm-project/llvm/include/llvm/IR/MatrixBuilder.h

Source group: `group-006215-ed410e17fc55`
Grouped report: `Docs/researches/groups/group-006215-ed410e17fc55_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/MatrixBuilder.h`
- Purpose: Helper for constructing matrix-related LLVM IR and matrix intrinsic calls through `IRBuilderBase`.
- Important symbols/configuration:
  - Stores `IRBuilderBase &B`; `getModule()` derives the current module from insertion point.
  - High-level builders emit intrinsics for column-major load/store, transpose, multiply, and row/column-major transforms.
  - Scalar/matrix arithmetic helpers (`CreateAdd`, `CreateSub`, `CreateScalarMultiply`, `CreateScalarDiv`) auto-splat scalar operands to fixed-width vectors when needed.
  - `CreateMatrixInsert` and `CreateIndex*` encode matrix element addressing using either column-major or row-major layout.
  - `CreateIndexAssumption` emits `llvm.assume` if an index bound is not a compile-time truth.
- Dependencies: IR builder/instruction/type/value classes, intrinsics, alignment support.
- Integration role: Shared lowering utility for frontends/backends/passes that want matrix semantics expressed via LLVM matrix intrinsics or vectorized indexing.
- Risks:
  - Many helpers assert fixed-width vectors and reject scalable vectors.
  - `getModule()` assumes a valid insertion block/function/module chain.
  - Comments note transpose-based row/column-major transforms are backend-assumption-sensitive and not universally correct for every lowering path.
- Study notes: Compare the index formulas with the load/store intrinsics’ expected memory layout; this file mostly encodes layout conventions plus light type adaptation.
