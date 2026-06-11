# Research: sources/llvm-project/clang/lib/CodeGen/CodeGenABITypes.cpp

Source group: `group-004886-47824fa7995a`
Grouped report: `Docs/researches/groups/group-004886-47824fa7995a_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CodeGenABITypes.cpp`
- Purpose: thin public wrapper layer exposing ABI-oriented type/function-signature queries on top of private `CodeGenTypes` and `CGCXXABI` internals.
- Important symbols: wrappers such as `arrangeObjCMessageSendSignature`, `arrangeFreeFunctionType`, `arrangeCXXMethodType`, `arrangeCXXMethodCall`, `arrangeFreeFunctionCall`, `convertFreeFunctionType`, `convertTypeForMemory`, and `getLLVMFieldNumber`; helper extractors `getImplicitCXXConstructorArgs` and `getCXXDestructorImplicitParam`.
- Dependencies: delegates almost everything into `CodeGenModule`, `CodeGenTypes`, `CGCXXABI`, and `CodeGenFunction`. It also relies on `CGFunctionInfo` and record-layout support.
- Integration role: this is an external-facing shim for tools or subsystems that need ABI lowering answers without direct access to `CodeGenTypes`. It avoids duplicating ABI logic while exposing stable utility entry points.
- Risks: several helpers construct a dummy/suppressed `CodeGenFunction`; correctness depends on comments’ assumptions that certain contextual behaviors cannot occur in these code paths. `convertFreeFunctionType` returning `nullptr` when the lowered LLVM type is not a function type is a notable edge case.
- Study notes: this file is mostly delegation glue. The interesting parts are the two helper functions that synthesize minimal `CodeGenFunction` state to ask ABI questions outside normal function emission.
