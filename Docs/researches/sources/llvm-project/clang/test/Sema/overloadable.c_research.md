# Research: sources/llvm-project/clang/test/Sema/overloadable.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/overloadable.c`
- Purpose: major coverage for the `overloadable` attribute in C: subject restrictions, redeclaration rules, function-pointer/address-taking behavior, enable_if interplay, prototype requirements, ambiguity, local-vs-global scope, and unmarked-overload extension rules.
- Key symbols: overload sets `f`, `accept_funcptr`, `promote`, `invalid`, `disabled`, `wg_foo`, `to_foo0`..`to_foo10`, `not_a_pointer`.
- Integration/risk/study: one of the densest Sema policy files here. It is the main map for Clang’s nonstandard C overloading model and its many edge conditions.
