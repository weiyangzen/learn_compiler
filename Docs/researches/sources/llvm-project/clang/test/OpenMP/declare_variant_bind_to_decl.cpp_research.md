# Research: sources/llvm-project/clang/test/OpenMP/declare_variant_bind_to_decl.cpp

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_variant_bind_to_decl.cpp`
- Purpose: codegen test for `implementation={extension(match_any, bind_to_declaration)}` so variant selection binds at declaration rather than only definition.
- Important symbols/config: defines `foo()`, then redeclares `foo` inside `begin declare variant`; `main()` should call synthesized `foo$ompvariant$...` rather than base `_Z3foov`.
- Dependencies/integration: Itanium mangling, LLVM IR call-site rewriting, and generated variant thunk naming.
- Risks/study notes: narrow but ABI-relevant; any change to variant thunk generation or selection timing will trip this.
