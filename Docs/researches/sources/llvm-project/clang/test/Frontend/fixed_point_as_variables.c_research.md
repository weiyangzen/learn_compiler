# Research: sources/llvm-project/clang/test/Frontend/fixed_point_as_variables.c

Source group: `group-005823-282577b468ae`
Grouped report: `Docs/researches/groups/group-005823-282577b468ae_research.md`

## `sources/llvm-project/clang/test/Frontend/fixed_point_as_variables.c`
- Purpose: parser/semantic check that `_Accum` is only treated as the fixed-point keyword when fixed-point support is enabled.
- Important symbols: `int _Accum;` plus `#ifdef FIXED_POINT` expected diagnostics.
- Dependencies/config: one run without `-ffixed-point`, one with it and `-DFIXED_POINT=1`; uses `-verify`.
- Integration role: guards the tokenization/specifier path so `_Accum` can still behave like an identifier in non-fixed-point mode, but conflicts as a type-specifier when enabled.
- Risks: this is a very syntax-sensitive test; diagnostic wording and source location must stay stable.
- Study notes: useful minimal example of feature-gated keyword behavior.
