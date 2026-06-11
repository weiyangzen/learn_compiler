# Research: sources/llvm-project/clang/lib/CodeGen/CodeGenTypes.h

Source group: `group-004889-868484fc6cf3`
Grouped report: `Docs/researches/groups/group-004889-868484fc6cf3_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CodeGenTypes.h`
- Purpose: declares `CodeGenTypes`, the cross-module type-lowering and function-signature arrangement service used by CodeGen.
- Important symbols/configuration: caches for Objective-C interface opaque types, `CGRecordLayout`s, `RecordDeclTypes`, `CGFunctionInfo` nodes, `TypeCache`, and records with opaque member pointers. Public APIs cover type conversion (`ConvertType*`), function type generation (`GetFunctionType*`), ABI arrangement (`arrange*` family), record layout (`ComputeRecordLayout`, `getCGRecordLayout`), convertibility checks, zero-initializability, and address-space selection.
- Dependencies: includes `CGCall.h`, Clang ABI and `CGFunctionInfo`, LLVM module/types, and forward declarations for the AST/runtime/ABI pieces it coordinates.
- Integration role: this class is the typed interface between AST semantics and LLVM IR shapes. `CodeGenModule`, call emission, vtable generation, kernel entry-point setup, and record layout all flow through it.
- Risks: interface surface is large and mixes caching, ABI arrangement, and type lowering. Incorrect caller choice among `arrangeFunctionDeclaration`, `arrangeCall`, `arrangeFreeFunctionType`, `arrangeDeviceKernelCallerDeclaration`, etc., can produce wrong LLVM signatures even if raw type conversion is correct.
- Study notes: the “three families” comment on arrangement methods is key. It explains why declaration signatures, abstract function types, and concrete call-site lowering are separated.
