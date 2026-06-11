# Research: sources/llvm-project/clang/lib/Sema/SemaWasm.cpp

Source group: `group-004984-daff855ff9ce`
Grouped report: `Docs/researches/groups/group-004984-daff855ff9ce_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaWasm.cpp`
Purpose: WebAssembly-specific semantic checks for builtins and import/export attributes.

- Important symbols/configuration:
  - `CheckWasmBuiltinArgIsTable`, `CheckWasmTableElement`, `CheckWasmBuiltinArgIsInteger` are the shared validators for wasm table builtins.
  - Builtin handlers cover `ref.null extern`, `ref.null func`, `ref.is_null extern`, and table operations: `get`, `set`, `size`, `grow`, `fill`, `copy`.
  - `BuiltinWasmRefNullFunc` synthesizes a special funcref-annotated pointer type using `LangAS::wasm_funcref` and `attr::WebAssemblyFuncref`.
  - `BuiltinWasmTestFunctionPointerSignature` validates a function pointer and applies ABI-specific restrictions for `"experimental-mv"` by rejecting struct/union params and returns.
  - `CheckWebAssemblyBuiltinFunctionCall` is the builtin dispatcher keyed by `WebAssembly::BI_*`.
  - `mergeImportModuleAttr`, `mergeImportNameAttr`, and the `handleWebAssembly*Attr` methods enforce attribute merge/placement rules and attach `UsedAttr` where needed.
- Dependencies:
  - Uses `ASTContext` type construction, `TargetInfo` for ABI checks, builtin IDs from `TargetBuiltins.h`, and semantic attribute helpers from `Attr.h` / `Sema.h`.
  - Relies on WebAssembly reference-type predicates (`isWebAssemblyReferenceType`, `isWebAssemblyExternrefType`) already defined in type system support.
- Integration role:
  - This is the wasm target hook that validates builtin calls after general call formation but before later lowering/codegen.
  - It also governs source-level import/export attributes, so it influences symbol metadata consumed downstream by the backend/object writer.
- Risks:
  - Table validation is type-shape-based (`ArrayType` with wasm reference element); any frontend representation change for wasm tables would require coordinated updates here.
  - Type matching uses `hasSameType` on underlying pointers/types after dropping “insignificant qualifiers” by comment rather than explicit normalization, so representation details matter.
  - Attribute merging is permissive on duplicates but warns on mismatches; changes here affect source compatibility and duplicate-declaration behavior.
- Study notes:
  - The file is small and mostly dispatcher-style. The main semantic special case worth studying is how funcref/externref types are materialized and validated.
  - The ABI check in `BuiltinWasmTestFunctionPointerSignature` is the only place here where target ABI materially changes acceptance rules.
