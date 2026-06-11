# Research: sources/llvm-project/clang/include/clang/Support/RISCVVIntrinsicUtils.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Support/RISCVVIntrinsicUtils.h`
- Large utility surface for modeling RISC-V vector intrinsic types and intrinsic records: modifiers/enums, `Policy`, `PrototypeDescriptor`, `LMULType`, `RVVType`, `RVVTypeCache`, `RVVIntrinsic`, and compact `RVVIntrinsicRecord`.
- Important mechanics include prototype parsing, cached type synthesis from `(BasicType, LMUL, NF, modifiers)`, builtin/clang-builtin/C type string generation, policy bit encoding, and intrinsic naming/suffix derivation.
- Integration/risk: this header shapes builtin generation and codegen coordination for RVV. Many validity rules are deferred to `RVVType::verifyType`; cache correctness and policy encoding stability are high-value study points.
