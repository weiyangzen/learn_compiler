# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCXXABI.h

Source group: `group-004858-613fb4d125b0`
Grouped report: `Docs/researches/groups/group-004858-613fb4d125b0_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCXXABI.h`
Purpose: abstract contract for C++ ABI-specific CIR code generation.

Important symbols/configuration:
- Central class: `CIRGenCXXABI`
- Major responsibility groups:
  - structor emission/signature shaping: `emitCXXStructor`, `buildStructorSignature`, `getImplicitConstructorArgs`, `addImplicitStructorParams`
  - virtual dispatch/vtables/thunks: `buildVirtualMethodAttr`, `getVirtualFunctionPointer`, `emitVTableDefinitions`, `emitVirtualInheritanceTables`, `performThisAdjustment`, `performReturnAdjustment`, `setThunkLinkage`
  - RTTI/exceptions/casts: `emitDynamicCast`, `emitTypeid`, `emitThrow`, `emitRethrow`, `getAddrOfRTTIDescriptor`
  - destruction/deletion: `emitDestructorCall`, `emitVirtualDestructorCall`, `registerGlobalDtor`, `emitVirtualObjectDelete`
  - array cookies and zero-initialization policy
- Helper structs:
  - `AddedStructorArgCounts`
  - `AddedStructorArgs` with prefix/suffix `Arg` entries
- Stores `CIRGenModule &cgm` and `std::unique_ptr<MangleContext> mangleContext`.

Dependencies:
- Broadly coupled to `CIRGenCall`, `CIRGenCleanup`, `CIRGenFunction`, `CIRGenModule`
- AST mangling, C++ declarations, delete/new expressions, vtable-related types

Integration role:
- This is the ABI seam for most nontrivial C++ lowering decisions in CIR.
- `CIRGenModule`, `CIRGenFunction`, and call arrangement code consult it for hidden params, `this` typing, constructor/destructor variants, vtables, RTTI, thunks, and global destructor registration.

Risks:
- Very large abstract surface; incomplete implementations will fail in many unrelated parts of C++ codegen.
- Several defaults are intentionally permissive (`canCallMismatchedFunctionType`, `adjustThisArgumentForVirtualFunctionCall`) and can be wrong for stricter targets unless overridden.
- State accessors (`getThisDecl`, structor implicit param/value setters) expose `CIRGenFunction` internals, so ABI and core codegen are tightly coupled.

Study notes:
- This header is a map of CIR’s C++ ABI problem space.
- The most useful reading strategy is to group methods by feature area rather than by declaration order.
