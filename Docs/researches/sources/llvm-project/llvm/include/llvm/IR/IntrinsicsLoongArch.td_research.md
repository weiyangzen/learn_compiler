# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsLoongArch.td

Source group: `group-006210-83f8deb26d81`
Grouped report: `Docs/researches/groups/group-006210-83f8deb26d81_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsLoongArch.td`

- Purpose: TableGen source for LoongArch LLVM intrinsics. It declares the LLVM IR intrinsic signatures, memory/optimization attributes, and Clang builtin spellings for scalar, atomic, LSX, and LASX operations.
- Important symbols/configuration:
  - `let TargetPrefix = "loongarch"` scopes intrinsic names under `llvm.loongarch.*`.
  - `MaskedAtomicRMW`, `LoongArchMaskedAtomicRMWFiveArg`, and their `multiclass` wrappers generate i32/i64 masked atomic RMW and cmpxchg families with pointer first arg, memory-only semantics, and immediate ordering/mode operands.
  - `BaseInt` wraps `Intrinsic` plus `ClangBuiltin<!subst("int_loongarch", "__builtin_loongarch", NAME)>`, so scalar/base intrinsics are exposed to Clang with `__builtin_loongarch_*` names.
  - `VecInt` and `DefaultAttrsVecInt` do the same for vector intrinsics, but use `__builtin*` naming and distinguish plain `Intrinsic` from `DefaultAttrsIntrinsic` for load-like ops.
  - Scalar/base definitions cover barriers (`break`, `dbar`, `ibar`, `syscall`), cache/CSR/IOCSR access, CRC/CRCC, CPU config, assertions, page-table helpers, and reciprocal/rsqrt estimate ops.
  - LSX section is heavily macro-generated with `foreach`, grouped by lane width and operand shape: binary vector ops, vector+immediate ops, widening/narrowing ops, ternary shuffle/select/FMA-like ops, splat/insert/extract, branch-on-zero/nonzero predicates, float ops, and load/store intrinsics.
  - LASX mirrors LSX at 256-bit vector widths, with extra LSX/LASX conversion intrinsics such as `cast_128`, `concat_128`, `extract_128_*`, `insert_128_*`.
- Dependencies visible here:
  - Relies on LLVM TableGen intrinsic infrastructure: `Intrinsic`, `DefaultAttrsIntrinsic`, `LLVMType`, `IntrinsicProperty`, `ImmArg`, `NoCapture`, `IntrNoMem`, `IntrReadMem`, `IntrWriteMem`, `IntrArgMemOnly`, `ArgIndex`, and builtin name substitution helpers.
  - Encodes ABI-relevant vector/scalar types directly (`llvm_v16i8_ty`, `llvm_v32i8_ty`, `llvm_i64_ty`, `llvm_ptr_ty`, `llvm_v8f32_ty`, etc.).
- Integration role:
  - This file is the declarative contract between Clang builtins, LLVM IR intrinsic IDs/signatures, and downstream LoongArch instruction selection/legalization.
  - Immediate annotations are especially important because many LoongArch vector/scalar instructions require constant operands and backend matching depends on that distinction.
  - Memory attributes on `vld`/`vst`/atomic families guide alias analysis and optimization legality.
- Risks:
  - The file is large and pattern-generated; a wrong vector type or copied operand list can silently misdeclare an entire intrinsic family.
  - `ImmArg` placement is critical. Any off-by-one in argument indexing changes frontend validation and backend lowering expectations.
  - LSX/LASX symmetry is mostly manual duplication at the pattern level; drift between 128-bit and 256-bit variants is easy to introduce.
  - Load/store intrinsics use different base classes (`DefaultAttrsVecInt` vs `VecInt`); inconsistent attribute choice could affect optimizer behavior.
- Study notes:
  - Read by family, not linearly: atomics, base scalar, LSX integer/vector control, LSX float, LSX memory, then LASX mirrors plus conversions.
  - The naming convention encodes operand widths and signedness (`*_bu`, `*_du`, `*_q_d`, etc.); decoding names is necessary to verify type signatures.
  - The `foreach inst = [...] in def int_loongarch_*` blocks are the core structure: each list usually shares one exact signature/property template.
