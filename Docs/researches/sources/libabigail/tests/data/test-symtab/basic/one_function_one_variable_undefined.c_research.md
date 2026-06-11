# Research: sources/libabigail/tests/data/test-symtab/basic/one_function_one_variable_undefined.c

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-symtab/basic/one_function_one_variable_undefined.c`
Declares external variable and function, then references both from a `static` local function. The only non-local ABI-relevant content should be undefined/imported references, not exported definitions. This fixture checks that symbol readers distinguish local code from unresolved external dependencies.
