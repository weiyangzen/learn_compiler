# Research: sources/llvm-project/clang/lib/InstallAPI/Visitor.cpp

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/InstallAPI/Visitor.cpp`
- Purpose: traverses Clang ASTs for InstallAPI and emits exported-symbol records for ObjC, C, and C++ declarations, including ABI-relevant synthesized symbols like vtables, RTTI, thunks, ctors, and dtors.
- Important symbols/configuration: `isExported`, `isInlined`, `getMangledName`, `getAccessForDecl`, `recordObjCInstanceVariables`, `VisitObjCInterfaceDecl`, `VisitVarDecl`, `VisitFunctionDecl`, `VisitCXXRecordDecl`, and `emitVTableSymbols`. C++ logic explicitly reasons about template specialization kinds, key functions, vtable linkage, weak-def RTTI suppression, and Itanium mangling helpers.
- Dependencies: Clang AST, parent-map/vtable APIs, LLVM mangler/data layout, InstallAPI verifier/context/frontend-record types.
- Integration role: this is the frontend symbol extractor that converts AST declarations into the Mach-O/TextAPI record model verified by `DylibVerifier`.
- Risks/study notes: export rules are intentionally ABI- and platform-policy aware, not just AST visibility checks. The C++ symbol emission path is subtle: inline handling, explicit instantiation handling, and recursive base-class vtable/RTTI emission can materially change exported symbol sets.
