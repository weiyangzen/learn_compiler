# Research: sources/llvm-project/clang/lib/CodeGen/CGCXXABI.h

Source group: `group-004873-7a038261d121`
Grouped report: `Docs/researches/groups/group-004873-7a038261d121_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGCXXABI.h`
Purpose: main abstract interface for C++ ABI-specific code generation in Clang.

Important symbols/configuration:
- Core state:
  - `CodeGenModule &CGM`
  - `std::unique_ptr<MangleContext> MangleCtx`
- Major ABI hook categories:
  - calling convention and signature shaping: `classifyReturnType`, `getRecordArgABI`, `buildStructorSignature`, `addImplicitStructorParams`
  - member pointer representation and operations
  - exceptions/RTTI/dynamic_cast
  - constructor/destructor emission and thunk behavior
  - virtual dispatch/vtable/vbtable/vptr operations
  - array cookies
  - guarded initialization and thread-local initialization
- Key helper types:
  - `RecordArgABI`
  - `AddedStructorArgs` and `AddedStructorArgCounts`
  - `ExactDynamicCastInfo`
  - `CatchRetScope` cleanup
- Factories:
  - `CreateItaniumCXXABI`
  - `CreateMicrosoftCXXABI`

Dependencies:
- Pulls in `CodeGenFunction.h`, LLVM forward declarations, and Clang ABI type machinery.
- Central contract point between generic CodeGen and ABI families.

Integration role:
- Defines almost every target/ABI-specific decision point for C++ lowering.
- Serves as the abstraction boundary used by `CodeGenModule`, `CodeGenFunction`, vtable code, EH code, and constructor/destructor generation.

Risks:
- Large interface surface means correctness depends on coherent overrides across many subsystems.
- Several default implementations exist in the `.cpp`; derived ABIs must know which are safe to inherit and which must be replaced.
- Cross-cutting concerns overlap here: linkage, EH, vtables, TLS, thunks, and object layout.

Study notes:
- Read this before any ABI-specific implementation file; it is the map of required behavior.
- The most important mental split is between representation decisions (types/layout/linkage) and emission hooks (IR-building for calls, thunks, init, EH).
