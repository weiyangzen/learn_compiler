# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsARM.td

Source group: `group-006208-2d10a96a1458`
Grouped report: `Docs/researches/groups/group-006208-2d10a96a1458_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsARM.td`
- Purpose: TableGen catalog for `llvm.arm.*` intrinsics. It covers classic ARM scalar ops, synchronization/barriers, VFP, coprocessor access, CRC/CMSE/HINT, NEON, MVE/Helium, crypto, dot/matmul/bfloat, and CDE extensions.
- Important structure:
  - `let TargetPrefix = "arm"` scopes all intrinsic names.
  - Scalar intrinsics are mostly direct `def int_arm_*` entries, often tied to `ClangBuiltin<"...">` and sometimes `MSBuiltin<"...">`.
  - Reusable NEON classes (`Neon_1Arg_Intrinsic`, `Neon_2Arg_Long_Intrinsic`, `Neon_Tbl*`, etc.) encode overload families via `LLVMMatchType`, `LLVMExtendedType`, `LLVMTruncatedType`.
  - MVE uses multiclasses (`MVEPredicated`, `MVEPredicatedM`, `MVEMXPredicated`) to mass-produce predicated/non-predicated variants and inactive-lane forms.
  - CDE intrinsics use multiclasses to generate scalar, accumulator, double-width, and predicated vector forms with immediate coprocessor selectors.
- Dependencies/configuration:
  - Relies on LLVM intrinsic TableGen primitives such as `Intrinsic`, `DefaultAttrsIntrinsic`, `IntrNoMem`, `IntrReadMem`, `IntrWriteMem`, `ImmArg`, `NoCapture`, `SDNPMemOperand`.
  - Frontend integration is explicit where `ClangBuiltin`/`MSBuiltin` names are attached; other defs are LLVM-only IR entry points.
  - Overload discipline is driven by `llvm_any*` types and match constraints rather than fixed signatures.
- Integration role:
  - This file is the ABI boundary between C/C++ builtins / LLVM IR intrinsics and ARM backend lowering.
  - Memory-effect annotations here directly affect optimization legality, especially for exclusives, barriers, structured loads/stores, GE/FPSCR state, and predicated MVE memory ops.
  - The NEON/MVE helper classes standardize large instruction families so backend and IR stay aligned on operand shapes.
- Risks:
  - Several blocks still say `TODO: Add applicable default attributes`; those intrinsics are more fragile for optimization and effect modeling.
  - Some intrinsics intentionally omit `IntrNoMem` because they touch flags or architectural state (`GE` bits, `FPSCR`, exclusives, barriers); misclassifying them would enable wrong-code.
  - MVE and NEON overload sets are dense and easy to misuse: immediate flags like signed/unsigned, saturate, round, top-half, exchange, subtract are encoded as plain `i32` parameters, so callers must know exact conventions.
  - Table lookup/load-store families return tuples or use many overloaded vectors; backend/frontend mismatches would be subtle.
- Study notes:
  - Read by feature cluster, not linearly: scalar ARM, NEON, crypto, MVE, CDE are mostly separate sublanguages.
  - The comments around NEON shifts and MVE reduction flags are high-value: they document semantic differences from normal LLVM ops and explain why dedicated intrinsics exist.
  - When tracing one intrinsic, first identify whether it is a simple `def`, a helper-class instance, or a multiclass expansion; that determines how many variants exist.
