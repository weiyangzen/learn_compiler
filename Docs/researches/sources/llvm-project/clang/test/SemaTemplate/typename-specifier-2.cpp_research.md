# Research: sources/llvm-project/clang/test/SemaTemplate/typename-specifier-2.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/typename-specifier-2.cpp`
Purpose: checks `typename` with dependent nested templates and layered typedef extraction. Symbols are `bind_metafun`, `add_pointer`, and `extract_type_type`; integration is mainly positive use plus one pointer-type mismatch diagnostic. Study note: this file is a compact example of `MetaFun::template apply<T>` and chained `typename` resolution.
