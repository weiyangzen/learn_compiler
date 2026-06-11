# Research: sources/llvm-project/clang/include/clang/Basic/riscv_andes_vector.td

Source group: `group-004797-944c3e2fd9f5`
Grouped report: `Docs/researches/groups/group-004797-944c3e2fd9f5_research.md`

## `sources/llvm-project/clang/include/clang/Basic/riscv_andes_vector.td`
- Purpose: TableGen builtin list for Andes-specific RISC-V vector extensions, layered on top of the generic RVV builtin framework.
- Important symbols/configuration:
  - Includes `riscv_vector_common.td`; all concrete records here are built from RVV helper classes such as `RVVConvBuiltin`, `RVVOutOp0Builtin`, and `RVVOutOp1Op2BuiltinSet`.
  - Feature blocks are explicit:
    - `xandesvbfhcvt`: BF16 conversion builtins like `nds_vfwcvt_s_bf16` and `nds_vfncvt_bf16_s[_rm]`.
    - `xandesvsintload`: INT4 load builtins `nds_vln8` and `nds_vlnu8`.
    - `xandesvpackfph`: packed FP16 fused multiply-add families `nds_vfpmadt` / `nds_vfpmadb`.
    - `xandesvdot`: dot-product families `nds_vd4dots`, `nds_vd4dotu`, `nds_vd4dotsu`.
  - Several extensions use `ManualCodegen` blocks instead of pure declarative lowering. Those blocks compute passthru/masked-off operands, optional FRM rounding mode handling, intrinsic type lists, and direct `CreateCall` construction.
  - Policy behavior is configured with `UnMaskedPolicyScheme = HasPassthruOperand`, `HasMasked = false`, or similar per extension block.
- Dependencies:
  - Strongly depends on the generic RVV builtin DSL from `riscv_vector_common.td`.
  - Manual codegen assumes Clang CodeGen/LLVM APIs (`SmallVector`, `llvm::PoisonValue`, `ConstantInt`, `CGM.getIntrinsic`, `Builder.CreateCall`).
- Integration role:
  - Extends Clang’s RISC-V builtin inventory with Andes vendor intrinsics while reusing the standard RVV naming/prototype infrastructure.
  - Manual codegen sections bridge places where Andes calling conventions or policy/rounding behavior do not fit the default RVV generator path cleanly.
- Risks:
  - The manual lowering paths are more brittle than pure declarative records; operand indexing depends on masking and policy combinations.
  - `SupportOverloading = false` in multiple blocks means API names are fixed and expansion mistakes are less likely to be caught by overload machinery.
  - Feature-guard fragmentation can hide subtle inconsistencies between extension families.
- Study notes:
  - Compare the pure declarative `nds_vd4dot*` family with the manual-codegen BF16/packed-FP sections to see where the common RVV framework is sufficient versus where vendor behavior needs custom emission.
  - Pay attention to policy and FRM handling; that is where most of the nontrivial logic is.
