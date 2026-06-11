# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsMips.td

Source group: `group-006210-83f8deb26d81`
Grouped report: `Docs/researches/groups/group-006210-83f8deb26d81_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsMips.td`

- Purpose: TableGen declaration file for MIPS-specific LLVM intrinsics, spanning classic DSP Rev 1/2 operations and the much larger MSA SIMD instruction set, with direct Clang builtin bindings.
- Important symbols/configuration:
  - Custom DSP type aliases at top: `mips_v2q15_ty`, `mips_v4q7_ty`, `mips_q31_ty`. These encode fixed-point DSP concepts on top of LLVM integer/vector types.
  - `let TargetPrefix = "mips"` scopes everything under `llvm.mips.*`.
  - Most entries are explicit `def` declarations combining `ClangBuiltin<"...">` with `Intrinsic` or `DefaultAttrsIntrinsic`.
  - DSP Rev 1/2 sections cover saturating add/sub, multiply-accumulate, extract/pack/precision-convert, comparisons, shifts, DSP control register access (`wrdsp`, `rddsp`), and specialized loads.
  - MSA section is broad and systematic: arithmetic, saturating arithmetic, averages, bit operations, compare/select, lane insert/extract/splat, vector shifts with register and immediate forms, vector floating-point, dot product, pack/interleave/shuffle, load/store, and GP-register helper ops like `lsa`/`dlsa`.
  - Immediate-restricted operands are marked with `ImmArg`, especially for lane indices, shifts, splats, immediate arithmetic, and register-control instructions.
  - Memory-touching intrinsics are selectively marked with `IntrReadMem`, `IntrArgMemOnly`, or use `DefaultAttrsIntrinsic`; many computational/vector ops are `IntrNoMem`.
- Dependencies visible here:
  - Uses the same LLVM intrinsic TableGen substrate as the LoongArch file: intrinsic classes, type aliases, memory-effect flags, `ImmArg`, and Clang builtin mapping.
  - Depends on LLVM vector/fp types including integer vectors and half/float/double vector forms such as `llvm_v8f16_ty`, `llvm_v4f32_ty`, `llvm_v2f64_ty`.
- Integration role:
  - Provides the frontend/backend contract for MIPS target builtins. Clang builtin names are fixed here, and LLVM IR uses these declarations to validate operand counts/types and optimization attributes.
  - For DSP ops, the file captures fixed-point semantics through type choice and naming rather than richer semantic metadata.
  - For MSA, the file effectively enumerates the vector ISA surface in IR terms; backend instruction selection likely depends on exact naming/signature correspondence.
- Risks:
  - This file is extremely repetitive and mostly hand-enumerated, so consistency errors are a practical risk: wrong builtin string, wrong vector width, missing `Commutative`, or absent `ImmArg`.
  - Some intrinsics that look pure lack `IntrNoMem`, while others use `DefaultAttrsIntrinsic`; any mismatch affects optimization and may be intentional, so edits need careful cross-checking.
  - Several comments note exceptions where ISA instructions use non-`__builtin_msa_*` names because they operate on GP registers; these are easy to mishandle if refactoring by naming pattern alone.
  - Lane index operands for `copy_*`, `insert_*`, and some shuffle-like ops are not uniformly annotated as immediates in the visible text; that distinction matters for codegen assumptions.
- Study notes:
  - Best reading strategy is by subsystem: DSP Rev 1, DSP Rev 2, then MSA.
  - Within MSA, paired families recur by lane width suffix (`_b`, `_h`, `_w`, `_d`) and by immediate vs register-controlled form (`addv_*` vs `addvi_*`, `sll_*` vs `slli_*`).
  - Comments are sparse but meaningful: they flag special builtin-prefix exceptions and help separate GP-register helpers from vector-register instructions.
  - When auditing, verify three things together: builtin spelling, LLVM type tuple, and intrinsic properties. Those three fields are the effective ABI/codegen contract here.
