# Research: sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/RISCV.cpp

Source group: `group-004894-4e11d74efa31`
Grouped report: `Docs/researches/groups/group-004894-4e11d74efa31_research.md`

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/RISCV.cpp`
- Purpose: lowers RISC-V scalar builtins and a very large set of RVV vector builtins, plus runtime CPU feature/model queries.
- Important symbols: policy bits `RVV_VTA`/`RVV_VMA`; many `LLVM_ATTRIBUTE_NOINLINE` RVV helper routines that normalize operand order, insert passthru poison values, add rounding/policy operands, and handle tuple/segment load-store forms; `EmitRISCVCpuInit`, `EmitRISCVCpuSupports`, and `EmitRISCVCpuIs`.
- Dependencies: `llvm/IR/IntrinsicsRISCV.h`, `llvm/TargetParser/RISCVISAInfo.h`, `llvm/TargetParser/RISCVTargetParser.h`, and generated lowering includes `riscv_vector_builtin_cg.inc`, `riscv_sifive_vector_builtin_cg.inc`, and `riscv_andes_vector_builtin_cg.inc`.
- Integration role: this file is the CodeGen adapter from Clang builtin signatures to LLVM’s RISC-V intrinsic families. It also loads runtime globals like `__riscv_feature_bits` and `__riscv_cpu_model` for `__builtin_cpu_*`.
- Risks: RVV lowering is highly convention-driven; correctness depends on exact operand rotations, policy insertion, tuple packing, and segment SEW metadata. Aggregate tuple args are loaded eagerly. `ntl_load` alignment for scalable vectors is derived from known-min element count only in visible code.
- Study notes: the scalar switch is relatively small; most complexity is in the RVV helpers plus generated include fragments. The helpers are effectively a calling-convention layer for LLVM’s pseudo-intrinsic APIs.
