# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenTypes.cpp

Source group: `group-004865-bbd87569709b`
Grouped report: `Docs/researches/groups/group-004865-bbd87569709b_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenTypes.cpp`
- Purpose: implements AST-to-CIR type lowering, record conversion/deferred layout, function signature arrangement, zero-initializability queries, and target address-space selection.
- Important symbols:
  - `convertType` is the main type-class switch for Clang types to CIR/MLIR types.
  - `convertTypeForMem` adapts memory representation lowering.
  - `convertRecordDeclType` manages incomplete record creation, recursion safety, deferred records, and final layout installation.
  - `getRecordTypeName` builds stable CIR record names.
  - Safety helpers `isSafeToConvert(...)` prevent recursive layout explosions and use `safeToConvertCache`.
  - `convertFunctionTypeInternal`, `isFuncTypeConvertible`, `arrangeCIRFunctionInfo`, `arrangeGlobalDeclaration` handle function typing/ABI-facing metadata objects.
  - `updateCompletedType` backfills previously seen incomplete tags.
- Dependencies: `CIRGenModule`, `CIRGenBuilder`, `CIRGenCXXABI`, `CIRGenFunctionInfo`, `CIRGenRecordLayout`, Clang AST/type system, target info, CIR dialect types.
- Integration role: foundational type-lowering service used by essentially every other CIR codegen component.
- Risks:
  - Unsupported types often degrade to `errorNYI` plus placeholder integer types; this keeps code moving but can mask missing coverage.
  - Record conversion depends on correct deferred-layout and recursion-safety bookkeeping; bugs there would affect many unrelated features.
  - Function-type comments note CIR defers ABI lowering later than classic codegen, so consumers must not assume classic LLVM-CodeGen behavior.
- Study notes: read `convertType` for coverage and `convertRecordDeclType` for lifecycle. The record path is more sophisticated than the scalar path because it supports opaque first-use then completion.
