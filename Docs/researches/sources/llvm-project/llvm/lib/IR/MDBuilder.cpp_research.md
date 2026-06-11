# Research: sources/llvm-project/llvm/lib/IR/MDBuilder.cpp

Source group: `group-006351-1889786be23d`
Grouped report: `Docs/researches/groups/group-006351-1889786be23d_research.md`

## `sources/llvm-project/llvm/lib/IR/MDBuilder.cpp`
- Purpose: convenience factory for constructing common metadata nodes with stable operand layouts.
- Important symbols: builders for `fpmath`, branch weights, function entry counts, ranges, callback encodings, RTTI prologues, PC sections, pseudo-probe descriptors, LLVM stats, and a large family of TBAA nodes/tags; `mergeCallbackEncodings()` appends callback encodings while asserting unique callee indices; `createMutableTBAAAccessTag()` strips immutability from old/new-format tags.
- Dependencies/configuration: depends on `MDString`, `ConstantAsMetadata`, `ConstantInt/FP`, `Function`, and profiling label constants from `ProfDataUtils.h`.
- Integration role: shared helper used by frontends and passes to emit metadata without manually re-encoding operand conventions.
- Risks: several builders intentionally return `nullptr` for degenerate cases (`createFPMath(0)`, full-range metadata); TBAA helpers support multiple schema versions and infer format from operands, so callers must pass correctly shaped nodes.
- Study notes: treat this file as a catalog of metadata wire formats; each helper name usually matches the consuming metadata kind directly.
