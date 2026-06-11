# Research: sources/llvm-project/clang/include/clang/Basic/riscv_vector.td

Source group: `group-004798-4aaf0892e3c6`
Grouped report: `Docs/researches/groups/group-004798-4aaf0892e3c6_research.md`

## `sources/llvm-project/clang/include/clang/Basic/riscv_vector.td`
- Purpose: master TableGen catalogue for Clang’s RISC-V Vector builtins, covering loads/stores, segmented ops, integer/floating arithmetic, reductions, masks, conversions, reinterpretation helpers, and extension-specific instructions.
- Important symbols/config: `TypeList`, `EEWList`, `NFList`, `IsFloat`, tuple helpers (`PVString`, `VString`, `FixedVString`), many `multiclass` templates (`RVVVLEBuiltin`, `RVVIndexedLoad`, `RVVUnitStridedSegLoadTuple`, pseudo builtin families). File-scoped `let` blocks control `UnMaskedPolicyScheme`, `MaskedPolicyScheme`, `HasMaskedOffOperand`, `RequiredFeatures`, `Log2LMUL`, `SupportOverloading`, `ManualCodegen`.
- Dependencies: directly includes `riscv_vector_common.td` and relies on its `RVVBuiltin` family plus common builtin-set templates. Many definitions are coupled to C++ codegen entry points via `ManualCodegen` callbacks such as `emitRVVVLEFFBuiltin`, `emitRVVFloatingConvBuiltin`, `emitRVVCreateBuiltin`.
- Integration role: this is the declarative source for generated builtin declarations, overloaded API names, header macros (`__riscv_vlenb`, `__riscv_vsetvl_*`, `__RISCV_VXRM`, `__RISCV_FRM`), and intrinsic mapping (`IRName`/`MaskedIRName`) used by Clang RVV frontend/codegen.
- Risks: very high combinatorial surface area; policy/overload naming collisions are handled ad hoc in places; feature gating (`zvfh`, `zvfbfa`, `zvfofp8min`, crypto/vector extensions) is easy to mis-specify; manual codegen hooks mean TableGen and C++ lowering must stay lockstep. Several special cases rely on poison passthrough insertion, so policy mistakes can silently change semantics.
- Study notes: read this by instruction family, not top-to-bottom. Track `let` scope carefully, because one scope can alter masking/policy semantics for hundreds of generated builtins.
