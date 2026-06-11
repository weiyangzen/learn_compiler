# Research: sources/llvm-project/clang/include/clang/AST/Mangle.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/Mangle.h`
- Purpose: declares the ABI-specific name mangling interfaces and helpers used across Clang.
- Important symbols: free `mangleObjCMethodName(...)`; abstract `MangleContext` with state for block IDs and anonymous struct numbering; concrete ABI subclasses `ItaniumMangleContext` and `MicrosoftMangleContext`; `ASTNameGenerator` convenience wrapper for producing one or all manglings for a `Decl`.
- Dependencies/configuration: depends on `GlobalDecl`, ABI enums, RTTI/vtable/thunk-related decls, diagnostics, and raw streams. The interface surface is broad: C++ names, thunks, RTTI, literals, ObjC methods, blocks, static guards, thread-local helpers, SEH artifacts, module initializers, and canonical type names.
- Integration role: central ABI boundary between AST semantics and emitted symbol names/debug names/tooling names. `GlobalDecl` is a major input because ctor/dtor/kernel flavor changes mangling.
- Risks: numbering state (`GlobalBlockIds`, `LocalBlockIds`, `AnonStructIds`, `FuncAnonStructSize`) is contextful and must be reset appropriately (`startNewFunction`). ABI differences are substantial; callers must use the right derived context instead of assuming uniform capabilities.
- Study notes: split the file into three layers: generic context/state, Itanium-only entry points, Microsoft-only entry points. `ASTNameGenerator` is a tooling-friendly façade over the lower-level mangler API.
