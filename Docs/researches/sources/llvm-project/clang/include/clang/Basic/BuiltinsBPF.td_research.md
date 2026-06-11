# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsBPF.td

Source group: `group-004783-7fe2fd2152de`
Grouped report: `Docs/researches/groups/group-004783-7fe2fd2152de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsBPF.td`
- Purpose: small TableGen registry for BPF-specific introspection/preservation builtins used around BTF/CO-RE style metadata handling.
- Important symbols/configuration: `PreserveFieldInfo`, `BtfTypeID`, `PreserveTypeInfo`, and `PreserveEnumValue`. All are `TargetBuiltin` records with explicit `Spellings`, variadic `Prototype` forms like `"long unsigned int(...)"`, and `CustomTypeChecking`.
- Dependencies: includes [`BuiltinsBase.td`](sources/llvm-project/clang/include/clang/Basic/BuiltinsBase.td) for `TargetBuiltin` and `CustomTypeChecking`.
- Integration role: these builtins are recognized by name in the frontend, but semantic meaning is delegated to custom checking/lowering rather than prototype-only validation. The variadic signatures make the record a recognition hook more than a full ABI description.
- Risks: because typechecking is entirely custom, the `.td` file alone does not reveal argument contracts. Research on actual accepted forms must continue in Sema/CodeGen sources, not from this file.
- Study notes: the naming strongly suggests preservation of source-level type/field/enum information for later BPF metadata emission, but this file only confirms the builtin surface and the need for custom handling.
