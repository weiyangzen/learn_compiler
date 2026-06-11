# Research: sources/llvm-project/clang/test/CIR/CodeGen/attribute-visibility.c

Source group: `group-005053-504110f29ec5`
Grouped report: `Docs/researches/groups/group-005053-504110f29ec5_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/attribute-visibility.c`
Purpose: checks translation of `visibility("hidden")` on globals and functions, alongside static/internal cases.

- Configuration: CIR, CIR-to-LLVM, and normal LLVM on `x86_64-unknown-linux-gnu`.
- Important symbols: `normal_var`, `hidden_var`, `normal_static_var`, `normal_func`, `hidden_func`.
- Dependencies/integration: validates CIR linkage/visibility flags and corresponding LLVM linkage keywords.
- Key behaviors: ordinary globals/functions are external or `dso_local`; hidden declarations get `hidden`; static storage becomes `private`/`internal`; function checks also confirm body emission.
- Risks: modest brittleness around exact CIR linkage spelling (`private`, `internal`, `dso_local`) and hidden-function formatting.
- Study notes: good small file for mapping source-level visibility attributes to CIR surface syntax.
