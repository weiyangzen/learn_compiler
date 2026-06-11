# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/CXXABILowering.cpp

Source group: `group-004868-6ae7eaa3046e`
Grouped report: `Docs/researches/groups/group-004868-6ae7eaa3046e_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/CXXABILowering.cpp`
- Purpose: MLIR conversion pass that rewrites CIR C++ ABI-sensitive types/ops/attrs into target-specific ABI form while staying in CIR. Main focus is member pointers, ABI-shaped records, and a few C++ runtime ops.
- Important symbols: `isCXXABIAttributeLegal` and `rewriteAttribute` define attribute legality/rewriting and must stay in lockstep; `CIRGenericCXXABILoweringPattern` handles any CIR/OpenACC op lacking a dedicated pattern; dedicated `matchAndRewrite` methods specialize `alloca`, `cast`, `constant`, `cmp`, `func`, `global`, `delete[]`, member ops, dynamic cast, method lookup, runtime-member lookup, and vtable typeinfo.
- Type conversion core: `CIRABITypeConverter` recursively lowers `PointerType`, `ArrayType`, `DataMemberType`, `MethodType`, `FuncType`, and `RecordType`. It uses a per-thread recursion stack plus temporary incomplete named records to break cycles, then `restoreRecordTypeNames()` strips the ABI-conversion prefix afterward.
- Dependencies/integration: relies on `cir::LowerModule` and its `getCXXABI()` hooks for all ABI policy; uses `DataLayout` for constant/global lowering and delete[] cookie/size math; legality is wired through `populateCXXABIConversionTarget`; generated pattern/type lists come from `CIRLowering.inc`.
- Special behavior worth noting: `lowerInitialValue` recursively lowers typed attrs for globals/constants, including arrays, records, pointers, string-literal array fast-path, and member/method constants. `DeleteArrayOp` lowering builds cleanup scopes plus optional destructor loop and cookie-aware delete call.
- Risks: attribute handling is brittle by design, because new attribute kinds default to illegal and unrewritten illegal attrs hit `DefaultUnreachable`; named record conversion is concurrency-sensitive; several delete forms are explicitly unsupported (`type-aware`, `destroying`, `aligned` delete); some assertions assume frontend invariants or hand-written CIR only.
- Study notes: this is the bridge between ABI-agnostic CIR C++ constructs and later target lowering. Read it together with `TargetLowering/LowerModule.*`, the CXX ABI implementation, and the generated `CIRLowering.inc` to see the full conversion surface.
