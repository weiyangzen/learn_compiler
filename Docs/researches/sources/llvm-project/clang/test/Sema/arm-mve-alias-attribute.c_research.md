# Research: sources/llvm-project/clang/test/Sema/arm-mve-alias-attribute.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-mve-alias-attribute.c`
Validator for `__clang_arm_builtin_alias`. It checks that the attribute only applies to functions, takes exactly one identifier argument, and that the identifier names an ARM builtin aliasable in this context. Study note: this is a narrowly scoped attribute sanity test.
