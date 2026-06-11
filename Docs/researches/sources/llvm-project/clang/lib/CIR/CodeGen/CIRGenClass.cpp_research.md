# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenClass.cpp

Source group: `group-004859-1d8baf40a45e`
Grouped report: `Docs/researches/groups/group-004859-1d8baf40a45e_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenClass.cpp`
Purpose: C++ class/structor emission for CIR. This file covers constructor prologues, member/base initialization, vtable setup, destructor cleanup scheduling, member-pointer addressing, array construction/destruction helpers, lambda forwarding, and base/derived pointer adjustment.

- Important symbols: `CIRGenModule::getMinimumClassObjectSize`, `CIRGenFunction::emitCtorPrologue`, `emitBaseInitializer`, `emitMemberInitializer`, `initializeVTablePointer(s)`, `getVTablePointers`, `emitCXXConstructorCall` overloads, `emitDelegatingCXXConstructorCall`, `enterDtorCleanups`, `getAddressOfBaseClass`, `getAddressOfDerivedClass`, `getVTablePtr`.
- Key helper cleanups/visitors: `CallBaseDtor`, `CallDelegatingCtorDtor`, `CallDtorDelete`, `DestroyField`, `DynamicThisUseChecker`. These tie class codegen into `EHScopeStack`.
- Dependencies: `CIRGenCXXABI` for ABI-specific structor/vtable/VTT work, AST layout queries (`ASTRecordLayout`, base/vbase offsets), CIR ops like `cir::VTableGetVPtrOp`, `cir::ArrayCtor`, `cir::ArrayDtor`, `cir::PtrStrideOp`.
- Integration role: central bridge from Clang C++ AST semantics into higher-level CIR structor/object-lifetime ops. It deliberately preserves explicit construction/destruction instead of eagerly lowering to memcpy/loops in several cases.
- Configuration-sensitive behavior: exceptions gate cleanup pushes; `StrictVTablePointers`, `OptimizationLevel`, `WholeProgramVTables`, `VirtualFunctionElimination`, `RelativeCXXABIVTables`, constructor-variant ABI support all change emitted paths.
- Visible design choice: CIR prefers explicit object construction over classic LLVM CodeGen memcpy shortcuts; array ctor/dtor emission is represented structurally and expected to lower later.
- Risks: many `MissingFeatures`/`errorNYI` gates around VTT parameters, MS ABI, strict-vptr laundering, sanitizers, trivial ctor/dtor lowering, ARC, address spaces, debug info, and inherited/delegating edge cases. Behavior is intentionally incomplete for several ABI-sensitive paths.
- Study notes: trace three flows first: constructor prologue (`emitCtorPrologue`), vptr init (`getVTablePointers` + `initializeVTablePointer`), and destructor cleanup stacking (`enterDtorCleanups`). Those define most class lifetime semantics here.
