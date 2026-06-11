# Research: sources/llvm-project/clang/lib/CodeGen/CGObjCGNU.cpp

Source group: `group-004882-3f2c8d02b381`
Grouped report: `Docs/researches/groups/group-004882-3f2c8d02b381_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGObjCGNU.cpp`

Purpose: implements Clang Objective-C code generation for GNU-family runtimes, emitting LLVM IR plus runtime metadata/layouts for GCC libobjc, GNUstep v1/v2, and ObjFW. The core abstraction is `CGObjCGNU : CGObjCRuntime`, with subclasses selecting runtime-specific message lookup, class/protocol/selector layout, startup registration, and direct-method behavior.

Important symbols and configuration:
- `LazyRuntimeFunction` lazily materializes runtime function declarations such as `objc_msg_lookup`, `objc_exception_throw`, property helpers, GC helpers, and init hooks.
- `CGObjCGNU` caches LLVM/AST types (`IdTy`, `SelectorTy`, `ProtocolTy`, `PropertyMetadataTy`, `ObjCSuperTy`, integer widths, pointer types) and runtime feature flags (`RuntimeVersion`, `ProtocolVersion`, `ClassABIVersion`, `usesSEHExceptions`, `usesCxxExceptions`).
- Runtime-version branching is pervasive via `isRuntime(...)`; ABI differences affect selector encoding, property layout, ivar offsets, protocol/class emission, startup sections, and exception behavior.
- Subclasses:
  - `CGObjCGCC`: legacy GCC ABI using `objc_msg_lookup` / `objc_msg_lookup_super`.
  - `CGObjCGNUstep`: slot-based GNUstep ABI using `objc_msg_lookup_sender` / `objc_slot_lookup_super`, optimized property setters, and C++ atomic object helpers.
  - `CGObjCGNUstep2`: GNUstep v2 ABI with explicit section-based registration, typed selector globals, COFF/ELF section handling, early-init support on Windows, richer property/protocol/class metadata, and direct-method prologues.
  - `CGObjCObjFW`: ObjFW dispatch, including stret-specific lookup functions and class-method direct dispatch via `[self self]`.
- Key emitted helpers include `GenerateMethodList`, `GeneratePropertyList`, `GenerateProtocol[List/Ref]`, `GenerateClass[Structure]`, `GenerateCategory`, `ModuleInitFunction`, `GenerateMessageSend`, `GenerateMessageSendSuper`, and `EmitIvarOffset`.

Dependencies:
- Heavy integration with Clang CodeGen (`CodeGenModule`, `CodeGenFunction`, `CodeGenTypes`, `CGCXXABI`, `ConstantInitBuilder`) and AST (`ObjC*Decl`, `ASTContext`, property/method/type encoding helpers).
- LLVM IR building depends on `Module`, `FunctionCallee`, `GlobalVariable`, `StructType`, `DataLayout`, `MDNode`, `Comdat`, section names, and linkage/visibility controls.
- Runtime coupling is strong: emitted symbols, section names, struct field order, magic values, and calling conventions must match external GNU/ObjFW runtimes.

Integration role:
- This file is the backend bridge from Clang Objective-C AST semantics to concrete GNU-runtime ABI artifacts.
- It owns:
  - message dispatch lowering, including legacy vs `objc_msgSend` paths and nil-receiver handling;
  - metadata emission for classes/categories/protocols/selectors/properties/constant strings;
  - exception/synchronization lowering (`@try`, `@throw`, `@synchronized`);
  - GC-era helpers and non-fragile ivar offset access;
  - module/class registration at load time, including ELF/COFF-specific loader integration.

Risks and tricky areas:
- ABI sensitivity is very high: field order, magic constants, section names, symbol mangling, and linkage semantics differ by runtime version and object format.
- Nil-message behavior is partially synthesized in Clang (`GenerateMessageSend`) for nontrivial return types or consumed parameters; this is subtle and calling-convention dependent.
- Windows/COFF paths are notably specialized: DLL import/export propagation, section sentinels, `.CRT$XC*` ordering, and `EarlyInitList` patchups.
- Direct methods are only meaningfully supported in GNUstep v2 / ObjFW subclasses; base `CGObjCGNU` leaves precondition/prologue as `llvm_unreachable`.
- Protocol/class placeholders and aliases are later replaced; ordering bugs could leave stale globals or broken references.
- GC support remains present but clearly legacy/fragile; several comments note imperfect runtime support.
- String/selector/type-encoding symbol mangling contains platform-specific escaping (`@`, `=`), which is easy to break.

Study notes:
- Start with `CreateGNUObjCRuntime()` to see runtime selection, then compare `LookupIMP` / `LookupIMPSuper` across subclasses.
- For metadata flow, trace `GenerateClass`, `GenerateCategory`, `GenerateProtocol`, then `ModuleInitFunction`.
- For dispatch correctness, study `GenerateMessageSend` and `GenerateMessageSendSuper`; they centralize nil handling, direct methods, dispatch mode, and runtime metadata tagging.
- For ABI deltas, compare `CGObjCGNU::GenerateClass` with `CGObjCGNUstep2::GenerateClass`; v2 is effectively a separate object model.
- Watch the distinction between emitted selector placeholders (`SelectorTable` aliases) and finalized selector globals during module init.
