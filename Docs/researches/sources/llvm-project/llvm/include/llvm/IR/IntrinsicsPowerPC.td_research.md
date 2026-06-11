# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsPowerPC.td

Source group: `group-006212-abe69b139d5b`
Grouped report: `Docs/researches/groups/group-006212-abe69b139d5b_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsPowerPC.td`
- Purpose: master TableGen catalog for PowerPC LLVM intrinsics, covering scalar PPC ops, AltiVec/VSX, HTM, atomic/AMO, crypto, MMA/DMR, XL-compat builtins, and assorted ISA-version-specific features under the `llvm.ppc.*` namespace.
- Important symbols/configuration: repeated `let TargetPrefix = "ppc"` blocks; reusable bases `PowerPC_Vec_Intrinsic` and `PowerPC_VSX_Intrinsic`; MMA multiclasses `PowerPC_MMA_ACC_*` and `PowerPC_MMA_DMR_*`; many convenience vector classes (`PowerPC_Vec_BBB_Intrinsic`, `...WWW...`, `...DDD...`, etc.) that encode fixed type shapes and `IntrNoMem`.
- Dependencies: relies heavily on core intrinsic TableGen machinery (`Intrinsic`, `DefaultAttrsIntrinsic`, `ClangBuiltin`, `LLVMMatchType`, `ImmArg`, `NoCapture`, memory-effect properties). Builtins are explicitly tied to Clang spellings like `__builtin_altivec_*`, `__builtin_vsx_*`, `__builtin_ppc_*`.
- Integration role: this file is the ABI contract between frontends/IR and PPC backend lowering. Attribute choices encode optimizer-visible semantics: immediate operands, side effects, memory access class, and whether tuple-like returns are used for MMA/DMR helpers.
- Risks: correctness depends on exact attribute modeling. Misplaced `ImmArg`, missing `IntrHasSideEffects`, or wrong memory flags could miscompile barriers, HTM, atomic helpers, FPSCR access, or fault/crypto operations. The file is also large and pattern-heavy, so copy/paste drift is a real maintenance hazard.
- Study notes: useful landmarks are scalar non-AltiVec intrinsics first, then reusable vector/VSX class definitions, then bulk AltiVec/VSX declarations, then HTM/MMA/atomics/vendor-compat tails. The repeated pattern of “builtin name + typed signature + property list” is the main reading strategy.
