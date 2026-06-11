# Research: sources/llvm-project/clang/include/clang/Sema/SemaWasm.h

Source group: `group-004812-6b312b24d08c`
Grouped report: `Docs/researches/groups/group-004812-6b312b24d08c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaWasm.h`
WebAssembly-specific sema interface for builtin validation and wasm import/export attributes. Important pieces are `CheckWebAssemblyBuiltinFunctionCall`, several reference/table builtin validators (`BuiltinWasmRefNullExtern`, `BuiltinWasmTableGet`, `BuiltinWasmTableGrow`, etc.), `BuiltinWasmTestFunctionPointerSignature`, attribute mergers for `WebAssemblyImportNameAttr` / `WebAssemblyImportModuleAttr`, and the three wasm attribute handlers. Dependencies include `TargetInfo`, `ParsedAttr`, `CallExpr`, and wasm-specific attrs from forward declarations; integration spans both target builtin semantics and import/export metadata attached to decls. Risks are signature-sensitive reference/table builtins and attribute merging semantics, both of which affect ABI-visible wasm linkage behavior.
