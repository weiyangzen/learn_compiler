# Research: sources/llvm-project/clang/lib/AST/Mangle.cpp

Source group: `group-004833-aaee85bf1978`
Grouped report: `Docs/researches/groups/group-004833-aaee85bf1978_research.md`

## `sources/llvm-project/clang/lib/AST/Mangle.cpp`
- Purpose: implements generic AST-side mangling support outside ABI-specific manglers, especially for Objective-C names, blocks, calling-convention-based C mangling, asm labels, and AST name enumeration utilities.
- Important symbols:
  - Free function `clang::mangleObjCMethodName(...)` formats Objective-C method symbols, with optional IR prefix byte and direct-ABI suffix `D`.
  - `MangleContext::shouldMangleDeclName` decides if a declaration needs mangling based on calling convention, modules-for-linkage, unique internal linkage, asm labels, GUID decls, or C++ naming rules.
  - `MangleContext::mangleName` is the main frontend mangling entry point, handling `AsmLabelAttr`, `MSGuidDecl`, wasm `main(argc, argv)`, ObjC methods, C++ names, and stdcall/fastcall/vectorcall decorations.
  - Block helpers: `mangleFunctionBlock`, `mangleGlobalBlock`, `mangleCtorBlock`, `mangleDtorBlock`, `mangleBlock`.
  - `emitLLDBAsmLabel` injects ctor/dtor kind metadata into LLDB synthetic function labels.
  - `ASTNameGenerator::Implementation` bridges frontend mangling and backend `llvm::Mangler::getNameWithPrefix`, and can enumerate multiple manglings for ObjC classes, constructors/destructors, and virtual thunks.
- Configuration/data dependencies:
  - Depends on `TargetInfo`, `TargetCXXABI`, LLVM `DataLayout`, backend mangler, vtable/thunk info, and language/runtime options.
  - Calling-convention mangling is target-sensitive, especially Microsoft ABI and wasm special-casing.
  - ObjC mangling differs for GNU-family runtimes vs non-GNU runtimes.
- Integration role:
  - Sits between AST declarations and final symbol spelling used by IR/codegen and tools.
  - Provides a stable service surface for AST consumers such as `ASTNameGenerator` and JSON dumping of mangled names.
  - Handles cases where frontend symbol spelling must coordinate with backend prefixes and target object format.
- Risks/edge cases:
  - Mangling decisions are ABI- and target-sensitive; wrong branch selection changes linker-visible symbols.
  - `AsmLabelAttr` bypasses normal mangling and can suppress/add the `\01` prefix depending on target prefix rules.
  - Stdcall/fastcall/vectorcall byte counts rely on complete parameter types; incomplete types truncate the calculation.
  - Multiple symbol variants for structors and thunks are easy to miss if a consumer assumes one mangling per decl.
  - GNU ObjC mangling is explicitly collision-prone around underscores.
- Study notes:
  - Best entry points for understanding behavior: `shouldMangleDeclName`, `mangleName`, then `ASTNameGenerator::getAllManglings`.
  - This file does not implement Itanium/MSVC full C++ encodings; it orchestrates when and how those encoders are used.
