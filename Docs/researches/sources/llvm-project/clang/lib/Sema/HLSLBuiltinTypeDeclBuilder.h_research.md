# Research: sources/llvm-project/clang/lib/Sema/HLSLBuiltinTypeDeclBuilder.h

Source group: `group-004961-08c333253c4a`
Grouped report: `Docs/researches/groups/group-004961-08c333253c4a_research.md`

## `sources/llvm-project/clang/lib/Sema/HLSLBuiltinTypeDeclBuilder.h`
- Purpose: public declaration surface for the HLSL builtin type builder used by sema to forward-declare and complete synthetic builtin classes.
- Important symbols: `BuiltinTypeDeclBuilder` constructors for existing records vs namespace/name creation; staged APIs such as `addSimpleTemplateParams`, `finalizeForwardDeclaration`, `completeDefinition`, `addBufferHandles`, `addTextureHandle`, `addLoadMethods`, `addSample*`, `addGather*`, `addAppendMethod`, `addConsumeMethod`, and private helpers for handle/resource plumbing.
- Dependencies/configuration: exposes reliance on `Sema`, `CXXRecordDecl`, `ClassTemplateDecl`, `FieldDecl`, `HLSLAttributedResourceType`, and LLVM HLSL enums `ResourceClass` / `ResourceDimension`.
- Integration role: defines the builder contract consumed by `HLSLExternalSemaSource.cpp`; the header shows the intended two-phase workflow: create/forward-declare first, then complete definitions on demand.
- Risks/study notes: field state is stored in a `StringMap<FieldDecl*>`, so method correctness depends on canonical member names; many APIs assume the record is still incomplete. Read this header first for the surface area, then map each method to the `.cpp` implementation.
