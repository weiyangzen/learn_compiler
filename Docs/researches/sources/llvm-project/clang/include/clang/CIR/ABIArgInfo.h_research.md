# Research: sources/llvm-project/clang/include/clang/CIR/ABIArgInfo.h

Source group: `group-004798-4aaf0892e3c6`
Grouped report: `Docs/researches/groups/group-004798-4aaf0892e3c6_research.md`

## `sources/llvm-project/clang/include/clang/CIR/ABIArgInfo.h`
- Purpose: minimal CIR-side representation of ABI lowering decisions for function arguments/returns.
- Important symbols/config: `cir::ABIArgInfo`, `Kind` enum with only `Direct` and `Ignore`, `typeData` for coerced type, `DirectAttrInfo { offset, align }`, factories `getDirect()` and `getIgnore()`.
- Dependencies: MLIR types (`mlir::Type`) and `clang/CIR/MissingFeatures.h`. Many query methods are stubbed behind `assert(!cir::MissingFeatures::abiArgInfo())`.
- Integration role: shared ABI metadata object for CIRGen and later passes when deciding how a source-level argument is represented in CIR.
- Risks: implementation is intentionally incomplete; methods like `isIndirect`, `isExtend`, and `canHaveCoerceToType` assert on missing-feature paths. Consumers must not assume parity with Clang CodeGen’s richer ABIArgInfo yet.
- Study notes: treat this as scaffolding for upstreaming. Current safe, implemented behavior is essentially “direct with optional coercion type” or “ignore”.
