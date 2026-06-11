# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenTypes.h

Source group: `group-004865-bbd87569709b`
Grouped report: `Docs/researches/groups/group-004865-bbd87569709b_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenTypes.h`
- Purpose: declares `CIRGenTypes`, the shared stateful type-lowering service for CIR codegen.
- Important symbols:
  - Caches/maps: `typeCache`, `recordDeclTypes`, `cirGenRecordLayouts`, `functionInfos`, `recordsBeingLaidOut`, `deferredRecords`, `safeToConvertCache`.
  - Main APIs: `convertType`, `convertTypeForMem`, `convertRecordDeclType`, `computeRecordLayout`, `getCIRGenRecordLayout`, `updateCompletedType`.
  - ABI/signature APIs: `arrange*` family, `getFunctionType`, `getTargetAddressSpace`, `isZeroInitializable`.
- Dependencies: ABI info, function-info and record-layout classes, Clang AST/type declarations, CIR types, LLVM dense set/small ptr set.
- Integration role: central cross-module service object coordinating type uniqueness, record layout completion, and function signature canonicalization.
- Risks:
  - The class mixes pure caches with mutable layout-state machines; callers must respect that record conversion can trigger recursive side effects.
  - The safe-to-convert cache validity depends on `recordsBeingLaidOut` and is explicitly cleared on state changes.
- Study notes: the header documents the three distinct “arrangement” families for function handling. That distinction matters when reading callers that choose between declaration typing, abstract function typing, and call-site typing.
