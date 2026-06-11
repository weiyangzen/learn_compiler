# Research: sources/llvm-project/llvm/include/llvm/Analysis/ObjCARCUtil.h

Source group: `group-006160-c356e51f86f6`
Grouped report: `Docs/researches/groups/group-006160-c356e51f86f6_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/ObjCARCUtil.h`
- Purpose: small utility layer around ARC attached-call operand bundles and retain/autoreleased-return-value marker conventions.
- Important symbols: `getRVMarkerModuleFlagStr`, `hasAttachedCallOpBundle`, `getAttachedARCFunction`, `attachedCallOpBundleNeedsMarker`, `isRetainOrClaimRV`, `getAttachedARCFunctionKind`.
- Dependencies: uses `ObjCARCInstKind`, `Function`, `CallBase`, and operand-bundle support in `LLVMContext`.
- Integration role: helps codegen/optimization distinguish ARC attached-call lowering details, especially marker-vs-no-marker behavior.
- Risks/study notes: attached-call handling assumes bundle input 0 is a `Function *`; `hasAttachedCallOpBundle` explicitly treats void-return calls specially because optimizations may erase meaningful return use.
