# Research: sources/llvm-project/clang/test/Index/preamble_macro_template.cpp

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/preamble_macro_template.cpp`
Purpose: test preamble reparse with template instantiation/macros in an included header, specifically under `-fno-delayed-template-parsing`. The main file just explicitly instantiates `foo(int *)` and defines `main`.

Important symbols/configuration: PCH from `%S/Inputs/preamble_macro_template.h`, explicit instantiation `template void foo(int *);`, and checks for specialization details plus cast expressions originating in the header. Dependencies are template instantiation visibility across precompiled preambles and parsing mode flags. Risk is that delayed-template-parsing differences could hide or defer AST nodes unexpectedly.

Study notes: the checks confirm the included header emits a fully materialized specialization AST, not just a declaration.
