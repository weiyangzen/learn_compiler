# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenBuiltinRISCV.cpp

Source group: `group-004857-d547fa91ab7e`
Grouped report: `Docs/researches/groups/group-004857-d547fa91ab7e_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenBuiltinRISCV.cpp`
Purpose: RISC-V builtin lowering for CIR, mostly as direct named intrinsic emission with a few builtins expanded to dedicated CIR bit operations.

- Important symbols: `emitRISCVBuiltinExpr` is the only entry point; `intrinsicName`, `returnType`, and `ops` are built from builtin metadata and then passed to `builder.emitIntrinsicCallOp`; `iceArguments` is queried from `ASTContext::GetBuiltinType` and used with `emitScalarOrConstFoldImmArg`.
- Dependencies: relies on Clang builtin ID metadata for constant-immediate requirements, `CIRGenFunction`/builder for type conversion and argument emission, and CIR ops `BitClzOp` and `BitCtzOp`.
- Integration role: serves as a thin target adapter from Clang RISC-V builtins to CIR intrinsic names such as `riscv.orc.b`, `clmul`, `riscv.clmulh`, `riscv.xperm4`, `riscv.sha256sig0`, `riscv.pause`, and others.
- Implemented behavior visible here: most supported builtins just select an intrinsic name and call `emitIntrinsicCallOp`; `clz` and `ctz` are lowered directly to CIR bit-count ops with `poison_zero=false`, then cast to the user-visible return type if needed.
- Risks: unsupported cases call `errorNYI`, including CPU feature builtins, cache/pause hints beyond `pause`, and vendor extensions. The `default` in the main builtin switch is `llvm_unreachable`, so unexpected IDs are treated as programmer error rather than recoverable unsupported cases. Vector builtins are explicitly deferred.
- Study notes: this file is the cleanest example of the simple builtin-lowering path in CIR: gather args with ICE folding, choose a target intrinsic string, and emit it. The direct `clz`/`ctz` CIR lowering suggests a preference for target-independent CIR ops when semantics are already representable.
