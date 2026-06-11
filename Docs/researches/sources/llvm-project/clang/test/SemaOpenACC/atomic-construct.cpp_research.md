# Research: sources/llvm-project/clang/test/SemaOpenACC/atomic-construct.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/atomic-construct.cpp`
Purpose: exhaustive semantic validation suite for OpenACC `atomic` constructs. It covers directive legality, `if` clause parsing/conversion, and the statement-shape/type rules for `read`, `write`, `update`, and `capture` on scalars, pointers, overloaded operators, templates, and compound statements. Important fixtures are `Struct` with many overloaded operators, `getRValue<T>()`, and paired template/non-template functions that intentionally trigger instantiation notes. Integration role: primary Sema coverage for OpenACC atomic statement classification and diagnostic wording. Risks/study notes: diagnostics depend on nuanced distinctions between scalar-type requirements, lvalue checks, operator categories, and left/right subexpression matching; this is a hotspot for parser + semantic drift.
