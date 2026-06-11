# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsBase.td

Source group: `group-004783-7fe2fd2152de`
Grouped report: `Docs/researches/groups/group-004783-7fe2fd2152de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsBase.td`
- Purpose: foundational schema for structured builtin definitions across Clang. It defines attribute records, documentation records, builtin record classes, library/target/language specializations, and small helper abstractions.
- Important symbols/configuration: `Attribute` plus indexed/multi-index variants encode builtin attribute manglings; standard attributes include `NoReturn`, `Const`, `NoThrow`, `CustomTypeChecking`, `UnevaluatedArguments`, `RequireDeclaration`, `RuntimeLibraryFunction`, `Constexpr`, and `Consteval`. `Builtin`, `TargetBuiltin`, `LibBuiltin`, `LangBuiltin`, and `TargetLibBuiltin` are the main record classes.
- Documentation model: `DocumentationCategory`, `Documentation`, `Undocumented`, `InternalOnly`, and `ArgNames` support generated builtin reference docs. This is the base used directly by AMDGPU docs.
- Dependencies: self-contained within the prompt subset; other `.td` builtin files include it to share schema and attribute vocabulary.
- Integration role: this file is the contract layer between declarative builtin databases and downstream TableGen backends. Its `Prototype` string, attribute manglings, `Features`, `Header`, and `Languages` fields explain how target-specific records get interpreted uniformly.
- Risks: several comments note design debt, e.g. `FunctionWithBuiltinPrefix` misuse and `RequiredVectorWidth` not matching a more obvious attribute shape. Any change here is high-impact because it can alter semantics for every target-specific builtin table.
- Study notes: understanding this file makes the other `.td` files readable. The most important concepts are attribute mangling strings, record inheritance, and the split between recognition-only hooks (`CustomTypeChecking`, variadics) and fully described builtin signatures.
