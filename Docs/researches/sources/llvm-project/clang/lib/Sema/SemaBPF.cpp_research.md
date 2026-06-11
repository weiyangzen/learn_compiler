# Research: sources/llvm-project/clang/lib/Sema/SemaBPF.cpp

Source group: `group-004964-6f0e39f4ac0e`
Grouped report: `Docs/researches/groups/group-004964-6f0e39f4ac0e_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaBPF.cpp`
Purpose: BPF target-specific semantic checks for BTF/preserve-access-index builtins and the `preserve_access_index` attribute.

Important symbols/configuration:
- `CheckBPFBuiltinFunctionCall` validates exactly four BPF builtins:
  - `__builtin_preserve_field_info`
  - `__builtin_btf_type_id`
  - `__builtin_preserve_type_info`
  - `__builtin_preserve_enum_value`
- `isValidPreserveFieldInfoArg`, `isValidPreserveTypeInfoArg`, `isValidPreserveEnumValueArg` encode operand-shape rules for relocatable BTF metadata queries.
- Return types are rewritten to `unsigned int` or `unsigned long` depending on builtin kind.
- `handlePreserveAIRecord` recursively adds `BPFPreserveAccessIndexAttr` to all fields and nested records.
- `handlePreserveAccessIndexAttr` applies the explicit attribute to the record and recursively propagates the implicit form below it.

Dependencies:
- Uses AST node shape checks (`MemberExpr`, `ArraySubscriptExpr`, `DeclRefExpr`, `UnaryOperator`, `CStyleCastExpr`, enum declarations).
- Relies on integer constant evaluation for builtin flag arguments.
- Depends on BPF builtin IDs and BPF-specific diagnostics.

Integration role:
- Ensures BPF CO-RE/BTF-related builtins arrive in later stages with semantically valid operand shapes.
- The recursive attribute propagation prepares record trees for backend/debug-info style relocation processing.

Risks:
- Some decisions are intentionally deferred to the backend, especially array-element field-access ambiguity in `isValidPreserveFieldInfoArg`.
- Validation is shape-based and narrow; semantic drift between frontend checks and backend expectations would be easy to introduce.
- Recursive attribute propagation touches nested declarations broadly, so declaration-tree assumptions matter.

Study notes:
- This file is small but very ABI/tooling-relevant: these builtins exist to preserve type/field metadata for BPF loaders and relocations.
- The enum-value builtin is the strictest path and a good example of sema encoding a very specific canonical source pattern.
