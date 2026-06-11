# Research: sources/llvm-project/clang/lib/CodeGen/ItaniumCXXABI.cpp

Source group: `group-004891-28b30d03613d`
Grouped report: `Docs/researches/groups/group-004891-28b30d03613d_research.md`

## `sources/llvm-project/clang/lib/CodeGen/ItaniumCXXABI.cpp`
Implements Clang’s Itanium-family C++ ABI lowering for IR generation, including ARM/iOS, Apple ARM64, Fuchsia, WebAssembly, and XL variants. It is the concrete `CGCXXABI` used by `CreateItaniumCXXABI`, so this file is the main policy layer between Clang AST semantics and emitted LLVM IR/runtime ABI calls.

Important symbols and configuration:
- `ItaniumCXXABI` stores emitted `VTables` and deferred `ThreadWrappers`, and is parameterized by `UseARMMethodPtrABI`, `UseARMGuardVarABI`, and `Use32BitVTableOffsetABI`.
- ABI-specialized subclasses override narrow behaviors: constructor/destructor return conventions, array cookie layout, RTTI uniqueness, catch/terminate behavior, and global dtor registration.
- Major feature gates come from `LangOpts` and `CodeGenOpts`: `RelativeCXXABIVTables`, pointer authentication schemas, CFI/VFE/WPD devirtualization, `ThreadsafeStatics`, `CXAAtExit`, `AppleKext`, OpenMP device mode, sanitizers, and visibility/LTO checks.

Key implementation areas:
- Member pointers: representation, null encoding, conversions, comparisons, loads, and pointer-auth resigning. The file encodes the Itanium vs ARM virtual/non-virtual member-function-pointer split very explicitly.
- Object model: vtable address-point computation, vtable/VTT emission, virtual function lookup, virtual base offsets, ctor/dtor variant emission, alias/comdat decisions, and thunk generation.
- RTTI and casts: `typeid`, `dynamic_cast`, exact-dynamic-cast fast paths, `ItaniumRTTIBuilder`, RTTI visibility/uniqueness classification, and emission of standard typeinfo shapes (`__class_type_info`, `__si_class_type_info`, `__vmi_class_type_info`, pointer/member-pointer RTTI).
- EH/runtime glue: `__cxa_throw`, `__cxa_rethrow`, `__cxa_begin_catch`, `__cxa_end_catch`, `__cxa_bad_cast`, `__cxa_bad_typeid`, `__clang_call_terminate`.
- Initialization/destruction: guarded local statics (`__cxa_guard_*`), array cookies, `__cxa_atexit` / thread-atexit registration, TLS wrapper/init-function synthesis.

Dependencies and integration:
- Deeply coupled to `CodeGenModule`, `CodeGenFunction`, `CodeGenVTables`, AST record layout, mangling, LLVM IR builders/types/globals, and target info.
- Emits or references ABI runtime symbols directly, so binary compatibility depends on exact symbol names, linkage, visibility, and layout decisions here.

Risks:
- Extremely branchy target-dependent logic; small flag changes alter ABI-visible layouts or symbol/linkage behavior.
- Member-function-pointer and RTTI code mix pointer-auth, relative-vtable, sanitizer, and visibility logic; these paths are high risk for subtle miscompiles.
- Speculative vtable emission and ctor/dtor aliasing rely on linker/object-format assumptions.
- Catch initialization and guarded-init ordering are correctness-sensitive because they encode language lifetime and exception guarantees.

Study notes:
- Trace behavior through `CreateItaniumCXXABI`, then follow `UseARM*` and `RelativeCXXABIVTables` first; they explain many forks.
- For RTTI, start at `getAddrOfRTTIDescriptor` and `ItaniumRTTIBuilder::BuildTypeInfo`.
- For dynamic dispatch, connect `BuildMemberPointer`, `EmitLoadOfMemberFunctionPointer`, `getVirtualFunctionPointer`, and `emitVTableDefinitions`.
- For ctor/dtor ABI shape, focus on `NeedsVTTParameter`, `buildStructorSignature`, `emitCXXStructor`, and the alias/comdat helper logic.
