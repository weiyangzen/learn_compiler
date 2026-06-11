# Research: sources/llvm-project/clang/include/clang/CIR/Dialect/Builder/CIRBaseBuilder.h

Source group: `group-004798-4aaf0892e3c6`
Grouped report: `Docs/researches/groups/group-004798-4aaf0892e3c6_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Dialect/Builder/CIRBaseBuilder.h`
- Purpose: high-level builder convenience layer on top of `mlir::OpBuilder` for constructing CIR ops, attrs, and types.
- Important symbols/config: `OverflowBehavior` bitflags and helpers, `CIRBaseBuilderTy`, large utility surface for constants, zero-init attrs, loads/stores, allocas, globals, calls, casts, loops, vector ops, arithmetic, alignment helpers, method-pointer lowering (`createGetMethod`), and null/dummy values.
- Dependencies: CIR dialect ops/types/attrs, Clang `CharUnits` and address spaces, MLIR builder/types/ptr memory-space interfaces, LLVM APInt/align helpers, `MissingFeatures` guards.
- Integration role: this is the ergonomic construction API likely used throughout CIRGen and lowering passes instead of directly instantiating CIR ops.
- Risks: many helpers embed semantic repair or coercion, e.g. `createStore` bitcasts destination pointers when pointee types differ, `createFlagLoad`/`Store` force bool pointees, null helpers assert on unfinished features. That makes it powerful but easy to misuse if callers expect stricter typing.
- Study notes: the file is best understood in clusters: constants/attrs, memory, calls, casts, arithmetic, and layout helpers. `getZeroInitAttr` and `createGetMethod` are especially central because they encode nontrivial type semantics.
