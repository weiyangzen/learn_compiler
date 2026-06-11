# Research: sources/llvm-project/clang/test/ExtractAPI/typedef.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/typedef.c`
Rich typedef test in Objective-C header mode. It covers plain aliases (`MyInt`), pointer-to-incomplete-struct aliases (`BarPtr`) with preserved alias use in later function signatures, and block-pointer typedef `CustomType` reused as a parameter type; key fields are alias `type` encodings and replacement of raw underlying syntax with alias identifiers where appropriate. Risk: block syntax and alias-preservation behavior are both easy places for formatting regressions.
