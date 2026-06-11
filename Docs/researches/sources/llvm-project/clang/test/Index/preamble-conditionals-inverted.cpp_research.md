# Research: sources/llvm-project/clang/test/Index/preamble-conditionals-inverted.cpp

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/preamble-conditionals-inverted.cpp`
Purpose: smoke-test reparse behavior with an `#ifdef` block preceding ordinary code, where the guarded section is skipped because `FOO_H` is undefined. It asserts absence of errors.

Important symbols/configuration: one skipped `foo()` definition inside the `#ifdef`, followed by active `int foo() { return 0; }`. Dependencies are conditional-skipping logic in preamble reuse. Risk is low but targets stale-skip-state bugs.

Study notes: no AST checks; success criterion is clean reparsing.
